# Remote Service URL

固定入口页面，用于显示当前 DeepSeek Harness 和手机文件共享的最新访问地址。

页面地址：

https://menmanalex.github.io/Remote-Service-URL/

电脑上的 `ServiceWatchdog.ps1` 会管理固定 Microsoft DevTunnel 和两个本地服务。`Publish-ServiceURLs.js` 会把在线状态或“需要重新授权”状态写入 `status.json`。

- 在线时显示固定 DevTunnel 地址。
- DevTunnel 登录过期时显示“需要授权”，并在电脑上重新登录后自动恢复。
- DeepSeek Harness 与手机文件共享共用同一个固定 DevTunnel。

请不要把 GitHub Token、API Key 或其他凭据提交到此仓库。
