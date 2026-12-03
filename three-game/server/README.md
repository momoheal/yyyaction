# DuckOps 3D · TapTap 登录换票服务

这个版本用于托管 **TapTap H5 登录的 Node.js 后端**。请在 cloady 中创建一个常驻、可从公网访问的 HTTPS Web 服务，部署本目录 `three-game/server`。

| 部署项 | 配置 |
| --- | --- |
| 服务根目录 | `three-game/server` |
| 运行时 | Node.js 22 或更新版本 |
| 构建与依赖 | 无构建步骤，无第三方依赖 |
| 启动命令 | `npm start` |
| 监听端口 | 使用托管平台注入的 `PORT`，本地默认 `8787` |
| 健康检查 | `GET /healthz`，返回 HTTP `204` |
| 公网换票接口 | `POST /api/taptap/login`，同一路径处理 `OPTIONS` 预检 |

## 服务端环境变量

- `TAPTAP_MINIAPP_ID` 取 TapTap 开发者后台的 **小游戏 ID**。
- `TAPTAP_MINIAPP_SECRET` 取该小游戏对应的 **MiniApp Secret**。
- `TAPTAP_SESSION_SIGNING_KEY` 使用独立的随机密钥，至少 32 字节。
- `TAPTAP_H5_ORIGINS` 填写真机请求实测的 HTTPS `Origin`，多个值用逗号分隔。首次部署可留空，服务仍能通过健康检查，登录请求会返回 `403`。获取实际来源后更新环境变量并重新部署。

密钥由部署方在托管平台的环境变量中注入。网关需要保留客户端请求的 `Origin`、放行到换票路径的 `OPTIONS` 和 `POST`，并透传服务返回的 CORS 头。部署环境需要能出站访问 `cloud-miniapp.tapapis.cn` 的 HTTPS 接口。

## 交付给 H5 构建方

确认公网 `GET /healthz` 返回 `204` 后，回传**包含 `/api/taptap/login` 路径的完整公网 HTTPS URL**。游戏构建方会把该 URL 放入 `VITE_TAPTAP_LOGIN_URL`，构建并上传新的 TapTap H5 自测包。扫码取得实际 `Origin` 后，后端填入白名单，继续用同一个自测包验证登录。

[换票接口契约和真机调试说明](../docs/taptap-login-contract.md)
