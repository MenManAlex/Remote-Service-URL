# Remote Service URL

固定入口页面，用于显示当前 DeepSeek Harness 和手机文件共享的最新访问地址。

页面地址：

https://menmanalex.github.io/Remote-Service-URL/

电脑上的 `ServiceWatchdog.ps1` 会定期检查两个服务的 `Access-Info.txt`。地址发生变化时，`Publish-ServiceURLs.js` 会更新 `status.json` 并提交到本仓库。

请不要把 GitHub Token、API Key 或其他凭据提交到此仓库。
