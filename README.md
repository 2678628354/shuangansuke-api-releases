# 双安本机 API 完整版

[下载 Windows x64 完整版](https://github.com/2678628354/shuangansuke-api-releases/releases/download/v2.7.2/shuangansuke-api-2.7.2-win-x64.zip) · [所有版本和校验文件](https://github.com/2678628354/shuangansuke-api-releases/releases)

v2.7.2 支持查商品 ROI、预估利润和广告系列，也能创建或修改选品、复制 B 页、建立 A/B 关联、更新像素、检查域名和上传图片。需要使用自己的双安账号，操作范围由当前账号在中文 F 组、中文 C 组的实际权限决定。

## 在看板里使用

支持 API 管理的桌面版会随附完整版。打开「商品面板 → 连接 API」，在「独立完整版」里检查或安装更新。平时看板只读报表。用 Codex 做品前启动完整版，首次请在自己的双安页面点击插件，确认连接。

程序文件和本机登录分开保存。看板管理的完整版在看板关闭后仍可运行。使用完可以在相同入口停止服务。独立 ZIP 和看板管理的安装各自保存本机状态，请选一种方式使用。

## 单独安装

1. 将 Windows x64 完整 ZIP 全部解压到自己的可写目录，保留 `shuangansuke-api` 文件夹结构。只需安装一份。程序内含 Node.js 24 和 Windows 加密组件，需要 Windows x64 和 .NET Framework 4.x。
2. 双击 `Start-API.cmd`，保留窗口。打开[本机连接页](http://127.0.0.1:18767/)查看状态。若端口已被看板只读版使用，先在「商品面板 → 连接 API」停止内置服务。已有完整版运行时直接使用即可。
3. 在 Chrome 打开 `chrome://extensions`，开启开发者模式，选择「加载已解压的扩展程序」，指定 `assets\chrome-connector\extension`。已有配套插件可以继续用。
4. 登录自己的[双安后台](https://shuangansuke.com/)，在该网页点击「雙安一鍵連接 API」。回本机连接页核对部门权限。账号只有一个组的权限时请选择对应的组。
5. [检查本机状态](http://127.0.0.1:18767/health)，`version` 为 `2.7.2`，`productWritesEnabled` 和 `abPagesEnabled` 为 `true` 表示完整版在运行。`sessionLoaded` 只说明已加载登录，实际有效性请用 `GET /api/session/check` 核对。

使用独立 ZIP 时按 Ctrl+C 可停止服务。更新前先等正在进行的做品操作完成，再停止旧版。保留 `scripts\service\.state` 内的本机记录，同一台电脑、同一 Windows 用户下更新程序文件。请勿将运行过的目录重新打包转发。

## 让 Codex 调用

将解压的 `shuangansuke-api` 文件夹放入个人技能目录（常见位置为 `%USERPROFILE%\.codex\skills`），确保 `SKILL.md` 在文件夹第一层。已有自定义同名技能时请先保留原设置，也可以直接让 Codex 使用解压目录中的 `scripts\api-client.mjs`。先检查服务，再按实际需求发指令。

在解压目录用 PowerShell 运行下列只读示例。请按账号权限替换分组和日期。

```powershell
.\runtime\node.exe .\scripts\api-client.mjs get /health
.\runtime\node.exe .\scripts\api-client.mjs get /api/roi/groups
.\runtime\node.exe .\scripts\api-client.mjs get '/api/roi?group=F&date=2026-01-01&endDate=2026-01-07&splitMarkets=true&includeAdStatus=false'
.\runtime\node.exe .\scripts\api-client.mjs get /api/product-writes/schema
```

商品和系列支持按北京时间查询最多 93 天，含首尾。系列按市场过滤时同时传 `splitMarkets=true` 与两位大写 `market`。写入客户端默认只预检，实际保存需要明确授权、请求文件和唯一操作标识。写入接口的字段格式版本与服务版本单独维护。

## 登录和数据

- 仅监听 `127.0.0.1:18767`。启动完整版后，本机程序可以使用当前双安登录执行写入。只在本人信任的设备上运行，不要设置外网转发。
- 点击连接插件时，插件将该页面的双安登录凭证和用户 ID 交给本机服务。登录使用当前 Windows 用户的 DPAPI 加密保存。可在本机连接页点击「清除本機登入」。登出或登录失效后可能需要重新连接。
- 广告投放状态补充查询默认关闭。只有请求 `includeAdStatus=true` 才会尝试使用本机自备的 Windsor 配置查询关联广告户。程序不附带任何账号、广告平台授权或示例业务数据。
- `shuangansuke-api-core.zip` 与签名清单供看板自动安装。手动使用请选择上方包含运行环境的 Windows x64 完整包。GitHub 自动提供的源码存档只含仓库说明。
- 随包 Node.js 许可见 `runtime\LICENSE`。本机登录加密组件的源文件为 `scripts\service\session-crypto.cs`。
