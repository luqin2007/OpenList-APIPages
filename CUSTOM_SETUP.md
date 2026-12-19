# 自定义部署说明（设备 Token + 上游自动同步）

本目录是 `OpenListTeam/OpenList-APIPages` 的 fork，仅保留少量自定义文件，方便后续合并上游更新。

## 新增文件

- `wrangler.custom.jsonc`：自定义 Worker 配置，绑定 D1 `CUSTOM_DB`，部署时使用该配置。
- `.github/workflows/sync-upstream.yml`：定时检查上游 Release，自动合并、构建、部署并回传状态。
- `src/custom/*`：设备 Token、百度令牌刷新、同步状态接口。
- `frontend/src/custom/*`：顶部失败警告条与右下角设备令牌管理面板。

## 1. 准备 GitHub 仓库

1. 在 GitHub 创建自己的 fork（或空仓库）并推送本仓库 `main` 分支。
2. 将本地 `origin` 改为你的仓库地址：

```bash
git remote set-url origin https://github.com/<你的用户名>/OpenList-APIPages.git
git push -u origin main
```

## 2. 创建 Cloudflare D1 数据库

```bash
cd openlist-api-pages
npx wrangler d1 create openlist-custom-db
```

把命令输出的 `database_id` 填入 `wrangler.custom.jsonc` 的 `d1_databases[0].database_id`，替换占位符 `REPLACE_WITH_YOUR_D1_DATABASE_ID`。

表结构会在第一次请求时自动创建，无需手动执行迁移。

## 3. 配置 Worker 变量与密钥

编辑 `wrangler.custom.jsonc`：

- `MAIN_URLS`：改为你的 Worker 域名（例如 `xxx.workers.dev` 或自定义域名）。
- `baiduyun_key`：百度网盘 AppKey（client_id）。
- `baiduyun_ext`：百度网盘 SecretKey（client_secret）。
- 其他云盘变量按需填写，不使用可保持占位符。

在 Cloudflare 设置以下 Secret（不要写入仓库）：

```bash
npx wrangler secret put DEVICE_ADMIN_PASSWORD --config wrangler.custom.jsonc
npx wrangler secret put SYNC_STATUS_TOKEN --config wrangler.custom.jsonc
```

说明：

- `DEVICE_ADMIN_PASSWORD`：设备令牌管理面板的密码，仅用于校验，不落库。
- `SYNC_STATUS_TOKEN`：GitHub Actions 上报同步状态用的 Bearer Token，自定义随机字符串。
- 不需要 `BAIDU_REFRESH_TOKEN` Secret。Worker 刷新百度令牌时直接使用已有的 `baiduyun_key`、`baiduyun_ext`（也兼容 `OPLIST_BAIDUYUN_KEY`、`OPLIST_BAIDUYUN_EXT`）。
- 真实百度 refresh_token 在部署后通过页面右下角“设备令牌” → 解锁 → “百度授权”保存一次到 D1（仅保存一次或更换授权时更新），设备端只拿设备 Token。
- `baiduyun_uid`（`OPLIST_BAIDUYUN_UID`）在上游源码中未被实际使用，可保持占位符。

首次部署：

```bash
npm ci
npm run build-web
npx wrangler deploy --config wrangler.custom.jsonc
```

## 4. 配置 GitHub Secrets（用于自动同步）

在仓库 `Settings -> Secrets and variables -> Actions` 新增：

- `CLOUDFLARE_API_TOKEN`：具有 Workers 部署权限的 Cloudflare API Token。
- `CLOUDFLARE_ACCOUNT_ID`：Cloudflare Account ID。
- `SYNC_STATUS_TOKEN`：与 Worker 上配置的值一致。
- `WORKER_URL`：Worker 访问地址，例如 `https://openlist-api-pages-custom.<subdomain>.workers.dev`（不带末尾 `/`）。

`GITHUB_TOKEN` 由 Actions 自动提供，用于读取上游 Release、合并与推送。若仓库保护规则禁止自动推送，请在分支保护中允许 GitHub Actions 推送，或改用 Personal Access Token。

## 5. 使用设备 Token

在 Worker 页面右下角点击“设备令牌”：

1. 输入部署时设置的 `DEVICE_ADMIN_PASSWORD` 解锁。
2. 首次使用时，在“百度授权”处粘贴一次真实百度 refresh_token 并保存（可用本工具的“服务端模式”通过 `baiduyun_key` / `baiduyun_ext` 完成一次百度授权得到）。
3. 输入设备名创建设备 Token（明文保存，可随时查看、复制、删除）。
4. 在 OpenList 的百度网盘存储中开启“使用在线 API”，API 地址填：

```
https://<你的 Worker 域名>/baiduyun/custom/renewapi
```

刷新令牌字段填写该设备的设备 Token。

上游原有 `/baiduyun/renewapi` 路由保持原样，不受影响。

## 6. 上游自动同步行为

- 每 6 小时（以及手动触发）检查 `OpenListTeam/OpenList-APIPages` 最新正式 Release。
- 若 Release 尚未合并：尝试 `git merge` 对应 tag → 构建前端 → 用 `wrangler.custom.jsonc` 部署 → 推送合并结果。
- 任一步失败（例如与自定义文件冲突）：不推送代码，并在 Worker 页面顶部显示红色警告条（含上游 tag 与 Actions 运行链接）。
- 下次手动重跑或定时重试成功后，警告条自动消失。
