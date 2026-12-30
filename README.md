# 双安本机 API 完整版

[下载 Windows x64 完整版](https://github.com/2678628354/shuangansuke-api-releases/releases/download/v2.8.5/shuangansuke-api-2.8.5-win-x64.zip) · [所有版本和校验文件](https://github.com/2678628354/shuangansuke-api-releases/releases)

v2.8.5 支持单独修改套餐说明中的 LINE，也能与商品客服账号一起更新。登录过期时，连接页会提示重新登录。继续支持 B 页模板切换、93 号同页结账核验。可查商品 ROI、预估利润和广告系列，也能创建或修改选品、复制 B 页、建立 A/B 关联、更新像素、检查域名和上传图片。需要使用自己的双安账号，操作范围由当前账号在中文 F 组、中文 C 组的实际权限决定。

## 在看板里使用

支持 API 管理的桌面版会随附完整版。打开「商品面板 → 连接 API」，在「独立完整版」里检查或安装更新。平时看板只读报表。用 Codex 做品前启动完整版，首次请在自己的双安页面点击插件，确认连接。

程序文件和本机登录分开保存。看板管理的完整版在看板关闭后仍可运行。使用完可以在相同入口停止服务。独立 ZIP 和看板管理的安装各自保存本机状态，请选一种方式使用。

## 单独安装

1. 将 Windows x64 完整 ZIP 全部解压到自己的可写目录，保留 `shuangansuke-api` 文件夹结构。只需安装一份。程序内含 Node.js 24 和 Windows 加密组件，需要 Windows x64 和 .NET Framework 4.x。
2. 双击 `Start-API.cmd`，保留窗口。打开[本机连接页](http://127.0.0.1:18767/)查看状态。若端口已被看板只读版使用，先在「商品面板 → 连接 API」停止内置服务。已有完整版运行时直接使用即可。
3. 在 Chrome 打开 `chrome://extensions`，开启开发者模式，选择「加载已解压的扩展程序」，指定 `assets\chrome-connector\extension`。已有配套插件可以继续用。
4. 登录自己的[双安后台](https://shuangansuke.com/)，在该网页点击「雙安一鍵連接 API」。回本机连接页核对部门权限。账号只有一个组的权限时请选择对应的组。
5. [检查本机状态](http://127.0.0.1:18767/health)，`version` 为 `2.8.5`，`productWritesEnabled` 和 `abPagesEnabled` 为 `true` 表示完整版在运行。`sessionLoaded` 只说明已加载登录，实际有效性请用 `GET /api/session/check` 核对。

使用独立 ZIP 时按 Ctrl+C 可停止服务。更新前先等正在进行的做品操作完成，再停止旧版。保留 `scripts\service\.state` 内的本机记录，同一台电脑、同一 Windows 用户下更新程序文件。请勿将运行过的目录重新打包转发。

## 让 Codex 调用

将解压的 `shuangansuke-api` 文件夹放入个人技能目录（常见位置为 `%USERPROFILE%\.codex\skills`），确保 `SKILL.md` 在文件夹第一层。已有自定义同名技能时请先保留原设置，也可以直接让 Codex 使用解压目录中的 `scripts\api-client.mjs`。先检查服务，再按实际需求发指令。

在解压目录用 PowerShell 运行下列只读示例。请按账号权限替换分组和日期。

```powershell
.\runtime\node.exe .\scripts\api-client.mjs get /health
.\runtime\node.exe .\scripts\api-client.mjs get /api/roi/groups
.\runtime\node.exe .\scripts\api-client.mjs get '/api/roi?group=F&date=2026-01-01&endDate=2026-01-07&splitMarkets=true&includeAdStatus=false'
.\runtime\node.exe .\scripts\api-client.mjs get /api/product-writes/schema
.\runtime\node.exe .\scripts\api-client.mjs get /api/checkout/schema
```

商品和系列支持按北京时间查询最多 93 天，含首尾。系列按市场过滤时同时传 `splitMarkets=true` 与两位大写 `market`。写入客户端默认只预检，实际保存需要明确授权、请求文件和唯一操作标识。写入接口的字段格式版本与服务版本单独维护。

## v2.8.5 修改套餐 LINE 和客服 LINE

使用 `PATCH /api/products/:id/line`，仅针对已授权的 A 页、B 页或未采用的 C 选品。先检查 `/health.packageLinePatchEnabled` 及 `GET /api/product-writes/schema` 中的 `lineScope.modes`。旧服务不支持套餐模式。

| 要改的位置 | 请求中的 lineScope | 修改范围 |
| --- | --- | --- |
| 套餐上的 LINE | `packages` | 只替换套餐内部名称 name 和外部名称 foreignName 中的 LINE 账号，包括不可销售的说明行 |
| 客服和套餐一起改 | `both` | 同一次保存同时处理商品客服和套餐账号 |
| 仅客服字段 | `contact` 或省略 | 只更新商品 sellerContactLine，兼容旧请求 |

1. 用 `GET /api/products/:id` 查看 `product.sellerContactLine`、`product.packageLines` 和 `product.revision`。用户说“改套餐上的 LINE”时用 `packages`，即使客服字段已是新账号也要独立检查套餐。若只改特定套餐，传 `componentIds` 字符串数组，使用摘要中的 componentId。省略时处理当前商品所有识别到的套餐 LINE。
2. 保存请求为 `line.json`，把示例账号和版本换成本次确认值。保留实际账号前缀 @。例如只修改套餐可用下面的请求。

       {"lineScope":"packages","sellerContactLine":"@example","expectedRevision":"当前版本","dryRun":true}

3. 用客户端 `write PATCH /api/products/:id/line --body line.json` 预检。核对 `plan.packageChanges` 的套餐 ID、内外名称字段和新旧账号，以及 `plan.changedFields`。只替换带 LINE 标识的账号，如「有任何問題可以私訊小編，LINE：@example」。不修改价格、数量、可售开关、详情、二维码、链接、像素或其他商品。无匹配、指定套餐不符或已采用的 C 选品会停止写入。
4. 仅在已授权且预检通过后，用同一请求加 `--execute --key SAVED_KEY`，替换为已保存的唯一标识。检查 `verified` 并独立读取两个位置的账号。结果不明时查询原标识的状态，不换标识重发。

## 回收和恢复选品

- 用 `GET /api/selections/:id/recycle-status` 查询状态。只有未采用且未关联 B 页的 C 选品可以移入回收站或恢复。此功能不提供永久删除。
- 仅在明确授权后，使用 `POST /api/selections/:id/recycle` 或 `POST /api/selections/:id/restore`。请求包含 `expectedRevision`、准确的内部编号字符串 `expectedInternalCode` 和 `dryRun`。恢复前重新读取版本和状态。
- 新增写入接口均默认预检。把路径的 `:id` 替换成商品字符串 ID。确认预检结果和授权范围后，在客户端命令中加 `--execute --key SAVED_KEY`，将 SAVED_KEY 替换为本次保存的唯一标识。保存后检查 `verified` 并独立回读账号或回收状态。响应不明时查询 `GET /api/write-operations/:key`，不要换标识重试。

## 单独切换 B 页模板

在完整版中，`GET /api/product-writes/schema` 的 `endpoints.patchTemplate` 为 `PATCH /api/products/:id/template`。支持切换到 `style93` 和 `style70`，只修改指定 B 页的模板，不同步源选品或其他页面。更新 API 不会改动任何商品。

1. 用 `GET /api/products/:id` 核对 B 页身份、当前模板与版本。记录原模板并确认可在后台恢复。已使用目标模板时跳过保存。
2. 请求文件只填 `templateCode` 和该页最新的 `expectedRevision`。配套客户端默认预检，检查返回的 `plan.from`、`plan.to` 和 `plan.changedFields`。
3. 获得该页修改授权后再按写入流程保存，并独立回读。若请求结果不明，使用原操作标识查询状态，避免重复提交。

## 查询双安后台的结账配置

先用 `GET /api/checkout/schema` 确认接口可用。服务版本看 `/health.version`。商品写入格式为 2.8.5，结账查询格式为 1。只读报表服务没有这些接口。商品参数用本次授权的 B 页字符串 ID。

| GET 路径 | 检查内容 |
| --- | --- |
| `/api/products/:id/checkout` | 只查双安后台。返回模板、地区、配送、运费、可售套餐 ID、保留后台原始字符串的套餐售价 `price`、件数、留言开关、版本和阻碍项 `blockers`。不返回详情 HTML、像素或客户资料。 |
| `/api/products/:id/checkout/compare?targetId=:targetId` | 只查双安后台。核对两页同部门、同源选品、地区、独立防抄内部名、专用 B 未关联 A、网站管理 ENABLE、配送覆盖和基础配置。用 `checks` 定位差异。 |
| `/api/products/:id/checkout/verify?revision=:revision&variantId=:variantId` | 需要核验页面行为时才使用。配套客户端自动加 `X-Checkout-Probe: isolated-v1`。取该页当前 `config.revision` 和选定的可售 `config.variants[].id`，每页单独运行。 |

前两项不启动浏览器。不传顾客资料、网页地址、脚本或登录凭证。核对用户另行指定的禁用域名和广告用途，不能仅凭 `backendCompatible` 决定发布。

### 如何解读 93 号模板结果

- 核对 `/health` 的 `templatePatchEnabled` 为 true，`inlineReloadTemplates` 包含 `style93`。查配置时，`config.guardMarkers` 仅表示商品详情中是否存在已知的购买和提交标记。null 表示无法检查，标记存在也不能证明代码已执行。
- 93 号以商品详情链接作为同页入口。核验成功时，`evidence.layout.type` 为 `inline`，`detailAndForm` 和 `inlineReloadVerified` 均为 true。它不检查旧的独立结账链接，也不写入域名规则或结账页脚本。
- 配送核验会等地区资源就绪，再检查城市、区域和门店。若页面版本在核验期间变化，重新读取配置后再判断。

### 可选的原生模板核验

仅适用于获授权的台湾 COMBO 商品和已启用的网站。该操作会读取商品公开页的必要资源，可能计入访问。需要 Windows 上的 Chrome 或 Edge。程序以临时用户目录运行独立无头浏览器，不接入日常标签页。仅允许读取对应站点的模板、指定商品和地区资源。镜像中移除商家详情 HTML，93 号模板仅保留无业务功能的测试标记，填写固定的模拟资料前停止全部资源读取。禁止向网站发送下单请求。网络受限或明确禁止任何浏览器时，使用前两项并保留未核验状态。

- `success` 表示查询完成。请另看 `frontendVerified`。核验包括 Vue 商品身份、购买和提交入口、套餐价格与原生总额、每种配送的两地联动、门店地址、留言控件及容量。返回实际 `componentQuantityField`，例如 `qty`。价差见 `totals[].difference`，仍须结合后台运费核实。未查询实时偏远地区附加费。
- 最后以指定套餐和一种实际配送，检查合成的 compact-v1 留言是否完整进入原生订单模型的 `userComment`，并要求观察到一次被阻断的提交。仅代表本次模板和配置。不能据此认定跨页转交、商家自定义脚本、所有地址或真实订单入库已验收。接口不读取订单，`persistenceVerified` 始终为 false。
- 结果为 false 时查看 `evidence.reason`。身份、价格、可售套餐、地区或留言框变化时停止使用旧结论。更新模板或配置后先重查版本。缺少已识别的浏览器、DNS 或网络不通、模板不能唯一匹配时，不将结果标为通过。

## 登录和数据

- 仅监听 `127.0.0.1:18767`。启动完整版后，本机程序可以使用当前双安登录执行写入。只在本人信任的设备上运行，不要设置外网转发。
- 点击连接插件时，插件将该页面的双安登录凭证和用户 ID 交给本机服务。登录使用当前 Windows 用户的 DPAPI 加密保存。可在本机连接页点击「清除本機登入」。登出或登录失效后可能需要重新连接。
- 广告投放状态补充查询默认关闭。只有请求 `includeAdStatus=true` 才会尝试使用本机自备的 Windsor 配置查询关联广告户。程序不附带任何账号、广告平台授权或示例业务数据。
- `shuangansuke-api-core.zip` 与签名清单供看板自动安装。手动使用请选择上方包含运行环境的 Windows x64 完整包。GitHub 自动提供的源码存档只含仓库说明。
- 随包 Node.js 许可见 `runtime\LICENSE`。本机登录加密组件的源文件为 `scripts\service\session-crypto.cs`。
