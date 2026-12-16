# 下载与校验

## 官方下载位置

只从官方 GitHub Releases 下载：

- [最新 Release](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/latest)

- [全部 Release](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases)

当前仓库只提供官方 APK、文档和版本记录，不在 Git 历史中提交 APK 源文件。

## 当前版本：0.32.208

发布日期：2026-12-16

本次更新：

1. 使用 VPN 时，若鉴权服务暂时不可用，网关会暂停。重新在线验证通过后，仅自动恢复此前运行且未被手动关闭的网关。
2. 历史站点的余额和用量按字段合并。只更新其中一项时，另一项保留原有记录。
3. 取消非流式请求或图像请求后，保留上游已返回的用量。主动取消不影响站点质量评分。
4. 智能选站并发更新多个站点的余额缓存时，避免一条更新覆盖另一条。
5. 网络诊断复用线路测速结果，区分 DNS 解析失败和 TLS 连接失败，并显示授权策略、最近一次授权进展和网关本机健康检查结果。
6. 网关日志达到 200 条后仍会持续刷新，显示最新请求。
7. 模型别名改绑后，按实际调用的模型分别统计，旧模型的记录不会算到新模型上。
8. 恢复备份时若回滚失败，可单独查看失败详情并重试回滚，保护原有数据。
9. 批量同步和单站刷新同时进行时，保留较新余额。重发上一条消息时保留当前草稿和附件。
10. IPTV 手动暂停后返回前台不再自动播放。减少反复返回论坛帖子时的重复监听。
11. 短剧批量删除支持处理完当前集后停止。更新续传收到长度异常的完整响应时保留已有进度。

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.208.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.208/LINUXDO_XIAOZHUSHOU-v0.32.208.apk)

- versionCode：`354`

- 大小：`104,361,506 bytes`（约 `99.53 MiB`）

- APK SHA-256：`5f13eec30b89edf1a18e72bfa3a19ec69d9e0ffa3cf73bcfd5540ea81be8bada`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，32 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

- Android 单元测试：4016 项，失败 0、错误 0、跳过 0；Lint 错误 0、致命错误 0、警告 355、提示 24。

- 验证边界：本页仅列自动化检查与安装包证据。VPN 下的网关暂停与恢复、实际账号授权、备份回滚重试和设备上的运行表现待真机验证。

- IPTV 第三方许可：[corresponding-source-20261125.tar.gz](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz)、[corresponding-source-20261125.tar.gz.sha256](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz.sha256)。

本页记录对应 0.32.208。核验其他版本时，请使用该版本的大小、哈希和证书指纹。

## Windows PowerShell

```powershell

Get-FileHash -LiteralPath '.\LINUXDO_XIAOZHUSHOU-v0.32.208.apk' -Algorithm SHA256

```

大小必须为 `104361506` 字节，SHA-256 必须完全一致。

## Linux / macOS

```bash

sha256sum LINUXDO_XIAOZHUSHOU-v0.32.208.apk

# 或

shasum -a 256 LINUXDO_XIAOZHUSHOU-v0.32.208.apk

```

## 安装前检查

以下任意一项不匹配，都不要安装：

- 地址不是 `github.com/aweijll/LINUXDO_XIAOZHUSHOU`；

- 文件名、版本号或大小不对；

- SHA-256 不一致；

- 签名证书不是本页记录的官方证书；

- APK 来自聊天群、网盘、私聊链接或不明镜像。

更新时直接覆盖安装，不要先卸载。卸载会删除 APP 私有数据。

## 授权验收范围

自 0.32.179 起隐藏内置 LinuxDo 登录按钮，保留“浏览器授权”入口。外置浏览器使用自身网络与登录会话。文件哈希、签名和自动检查用于确认安装包完整性，不代表真人登录、本人验证、同意授权及注册码绑定已完成；本页不声明内置授权问题已经修复。

## 历史版本校验

<details>
<summary>0.32.207（2026-12-15）</summary>

发布日期：2026-12-15

本次更新：

1.新增网络诊断，分别显示当前网络、VPN、后台接口、可信鉴权、LINUX DO 登录服务和本地网关状态。切换网络后自动重新测速。
2.切换网络时短暂复核。确认断网后暂停网关，回到前台且联网验证通过后恢复此前开启的服务。
3.修复流式错误响应长时间占用连接、回答中途断流仍记为成功的问题。
4.智能选站综合近期响应速度、成功率、断流率和价格。网关控制台新增并发、耗时、失败原因和最近使用的站点。
5.增强备份恢复中断后的启动保护，复用通过校验的完整更新临时包。
6.合并重复在线上报，开发者回复可先关闭，联网后补交已读确认。

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.207.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.207/LINUXDO_XIAOZHUSHOU-v0.32.207.apk)

- versionCode：`353`

- 大小：`104,338,444 bytes`（约 `99.50 MiB`）

- APK SHA-256：`859283217ac7e2b7e6a63a2e293bd968c0666e811f8e054b731e39443064fe6b`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，32 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

- Android 单元测试：3963 项，失败 0、错误 0、跳过 0；Lint 错误 0、致命错误 0、警告 353、提示 24。

- 验证边界：本页仅列自动化检查与安装包证据。VPN 切换、网关恢复、实际账号登录与设备上的运行表现待真机验证。

- IPTV 第三方许可：[corresponding-source-20261125.tar.gz](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz)、[corresponding-source-20261125.tar.gz.sha256](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz.sha256)。

</details>

<details>
<summary>0.32.206（2026-12-15）</summary>

发布日期：2026-12-15

本次更新：

1.修复开启 VPN 后误报离线的问题。已激活设备切换网络时，复核期间保持本地网关运行。
2.优先使用选中的可信鉴权线路。连接失败时可自动切换，服务限流或拒绝业务请求时不换线重试。
3.线路测速改用真实接口，分别显示鉴权服务和普通服务的测速结果。
4.按错误类型提示网络问题，便于区分设备离线、连接超时和服务异常。

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.206.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.206/LINUXDO_XIAOZHUSHOU-v0.32.206.apk)

- versionCode：`352`

- 大小：`104,318,904 bytes`（约 `99.49 MiB`）

- APK SHA-256：`2b70385c3f8e80512693ca2a1ca5c24c20df77273aab43421aef2b8aacef179c`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，32 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

- Android 单元测试：3907 项，失败 0、错误 0、跳过 0；Lint 错误 0、致命错误 0、警告 356、提示 24。

- 验证边界：本页仅列自动化检查与安装包证据。VPN 下的联网判断、鉴权线路切换、接口测速和网络错误提示均待真机验证。

- IPTV 第三方许可：[corresponding-source-20261125.tar.gz](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz)、[corresponding-source-20261125.tar.gz.sha256](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz.sha256)。

</details>

<details>
<summary>0.32.205（2026-12-09）</summary>

发布日期：2026-12-09

本次更新：

1.修复点击手机通知只打开 APP 首页的问题，论坛帖子与聊天消息可进入对应内容。
2.网关、模型候场、短剧下载、SSH 终端及视频中转通知进入对应页面。
3.修复多条通知目标相互覆盖，并完善冷启动、页面未就绪时的通知跳转。
4.优化论坛自动验证与请求恢复，减少无须手动操作的验证弹窗。
5.降低论坛后台刷新与草稿同步频率，修复发送失败时草稿保护及重复提交问题。

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.205.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.205/LINUXDO_XIAOZHUSHOU-v0.32.205.apk)

- versionCode：`351`

- 大小：`104,313,402 bytes`（约 `99.48 MiB`）

- APK SHA-256：`bdeb1db62bdef57b8d0adceb37a32bfb7fcf222fb8c82c37fdcb4338e5292865`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，32 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

- Android 单元测试：3885 项，失败 0、错误 0、跳过 0；Lint 错误 0、致命错误 0、警告 387、提示 24。

- 验证边界：此处仅列本版本自动化检查与安装包证据；手机通知点击、冷启动及系统回收后的恢复表现由使用者验证，本轮没有完成真机通知点击验收。

- IPTV 第三方许可：[corresponding-source-20261125.tar.gz](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz)、[corresponding-source-20261125.tar.gz.sha256](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz.sha256)。

</details>

<details>
<summary>0.32.204（2026-12-08）</summary>

发布日期：2026-12-08

本次更新：

1.修复资源浏览器允许麦克风后仍提示不可用的问题。
2.完善资源浏览器麦克风与摄像头的授权校验。

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.204.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.204/LINUXDO_XIAOZHUSHOU-v0.32.204.apk)

- versionCode：`350`

- 大小：`104,294,276 bytes`（约 `99.46 MiB`）

- APK SHA-256：`1a8e4867f87df626c1d8e2025be080884685d56e397832eb8b233d2e1c241889`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，32 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

- Android 单元测试：3873 项，失败 0、错误 0、跳过 0；Lint 错误 0、致命错误 0、警告 382、提示 24。

- 验证边界：此处仅列本版本自动化检查与安装包证据；Muse 的真机麦克风采集、摄像头画面及实际通话由使用者验证，本轮没有完成真机通话验收。网站权限、系统权限及设备行为仍以实际使用为准。

- IPTV 第三方许可：[corresponding-source-20261125.tar.gz](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz)、[corresponding-source-20261125.tar.gz.sha256](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz.sha256)。

</details>

<details>
<summary>0.32.203（2026-12-08）</summary>

发布日期：2026-12-08

本次更新：

1. 提升大肥鱼联网搜索的可用性；搜索异常、超时或没有可用结果时，自动尝试备用来源，并在恢复后重新启用优先来源。
2. 取消联网聊天中反复出现的模型连接弹窗，改用聊天内进度提示，保留停止操作和必要的外部工具授权。
3. 支持同轮最多三个独立网页并行读取，复用重复查询和页面资料，按近期可用性调整备用搜索来源，并优先整理与问题相关的正文。
4. 优先响应前台对话，减少工具执行记录的重复读写，完善后台记忆与前台请求的取消衔接。
5. 修复论坛切换账号时旧草稿和旧用户名查询结果可能影响新账号的问题，保留原账号的本机恢复草稿。
6. 修复 MCP 连接关闭期间的会话竞态，避免已完成的工具请求因连接正常关闭而被误判为失败。
7. 改善网页正文识别，过滤明确的加载空壳，补读页面内嵌且显式公开的文章数据；此功能不执行网页 JavaScript，仍不支持通用动态渲染。

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.203.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.203/LINUXDO_XIAOZHUSHOU-v0.32.203.apk)

- versionCode：`349`

- 大小：`104,294,357 bytes`（约 `99.46 MiB`）

- APK SHA-256：`fffcb3c75eb51f0e3959e2b4b944fe57028db81b97c390302e71881408b3636e`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，32 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

- Android 单元测试：3867 项，失败 0、错误 0、跳过 0；Lint 错误 0、致命错误 0、警告 382、提示 24。

- 验证边界：此处仅列本版本自动化检查与安装包证据；手机实际联网速度、长期搜索可用性、真实账号切换与设备运行效果仍由使用者实测。页面内嵌文章补读不等于通用 JavaScript 渲染。

- IPTV 第三方许可：[corresponding-source-20261125.tar.gz](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz)、[corresponding-source-20261125.tar.gz.sha256](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz.sha256)。

</details>

<details>
<summary>0.32.202（2026-12-07）</summary>

发布日期：2026-12-07

本次更新：

1. 修复未退出账号就清除数据或卸载后无法重新登录的问题：同一 LinuxDO 账号重新授权并输入原注册码，可恢复当前安装的绑定，旧安装的激活令牌随之失效。
2. 修复 SSH 文件复制覆盖自身及复制失败损坏原目标的问题，改为完整复制后替换；大文件使用分块传输，并完善双远程面板复制与失败提示。
3. 修复 APP 进程被回收后 WebDAV 定时备份可能静默跳过的问题，补充后台授权恢复、失败重试与跳过原因记录。
4. 修复论坛退出编辑时最新草稿可能未上传的问题，完善快速重开、连续关闭和切换账号时的草稿保护。
5. 修复网关将上游接口的 401 错误计入本地密钥失败、误封正常客户端的问题。
6. 保留同一版本切换下载线路时的断点进度，修复后台修改更新标题或说明后 APP 仍显示旧文案的问题。
7. 修复后台公益站移入回收站的参数错误及数据库迁移配置缺失，按功能拆分主界面代码，降低后续维护与回归成本。

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.202.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.202/LINUXDO_XIAOZHUSHOU-v0.32.202.apk)

- versionCode：`348`

- 大小：`104,273,671 bytes`（约 `99.44 MiB`）

- APK SHA-256：`3ec950b60ed33f7733e2326a6819ace546698a9b290614adc605fb5fa7546fe5`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，32 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

- Android 单元测试：3790 项，失败 0、错误 0、跳过 0；Lint 错误 0、致命错误 0、警告 382、提示 24。

- 验证边界：此处仅列本版本自动化检查与安装包证据；重装后的真实 LinuxDO 授权、手机后台定时备份、远程 SSH 文件复制和设备运行效果仍由使用者实测。

- IPTV 第三方许可：[corresponding-source-20261125.tar.gz](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz)、[corresponding-source-20261125.tar.gz.sha256](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz.sha256)。

</details>

<details>
<summary>0.32.201（2026-12-06）</summary>

发布日期：2026-12-06

本次更新：

1. 修复网关及 MCP 请求在特定错误响应后重复提交的问题，改善流式换站失败时的错误提示。
2. 修复强制更新信息无法刷新、旧下载失效后无法发现替代版本的问题，优化大安装包下载与磁盘空间检查。
3. 修复 MCP 配置跨设备恢复后的凭据问题，保留旧备份兼容；已删除或停用模型的聊天历史支持只读查看和文本导出。
4. 优化听书缓存：关闭后及时停止下载，避免错误网页被保存为音频，清理损坏缓存并自动管理缓存空间。
5. 修复短剧电视模式“自动连播”和“下一集预加载”开关不生效的问题。
6. 修复公告轮播、详情切换与论坛分页刷新的显示异常，优化公告大图加载，降低内存占用。
7. 移除设置中的独立 AI 签到入口，普通签到及其他功能保留。

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.201.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.201/LINUXDO_XIAOZHUSHOU-v0.32.201.apk)

- versionCode：`347`

- 大小：`104,259,161 bytes`（约 `99.43 MiB`）

- APK SHA-256：`3e5511f8b708c170f32e6ef8452bf24cd5a57e1d2988fd495ca37b5997b9425d`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，32 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

- Android 单元测试：3770 项，失败 0、错误 0、跳过 0；Lint 错误 0、致命错误 0、警告 382、提示 24。

- 验证边界：此处仅列本版本自动化检查与安装包证据，不代表真实收费上游、手机冷启动、电视遥控、播放或双设备恢复已完成实测。

- IPTV 第三方许可：[corresponding-source-20261125.tar.gz](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz)、[corresponding-source-20261125.tar.gz.sha256](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz.sha256)。

</details>

<details>
<summary>0.32.200（2026-11-30）</summary>

发布日期：2026-11-30

本次更新：

1. 模型测试区分“端点可用”和“可聊天”；只通过向量、重排或生图测试的模型不会被当作文本聊天模型。
2. 单个模型测试不再锁住其他行。不同模型可同时测试，一键测试也支持同站点并发；同一模型不会因重复点击而重复发出请求。
3. 大肥鱼支持最多三个并行对话。可在回复生成时另开对话，分别发送、切换和停止；同一对话里的上下文仍按顺序处理。
4. 同一轮中的联网搜索和独立的本地技能读取可并行，结果按模型请求顺序返回。需要确认、播放或有先后依赖的操作仍按顺序处理。

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.200.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/LINUXDO_XIAOZHUSHOU-v0.32.200.apk)

- versionCode：`346`

- 大小：`104,363,345 bytes`（约 `99.53 MiB`）

- APK SHA-256：`e6bdf79c1c5c72d27baa514983064e9ef895e9ac50a1ab03986815684ca2f349`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，32 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

- Android 单元测试：3630 项，失败 0、错误 0、跳过 0；Lint 错误 0、致命错误 0、警告 382、提示 22。

- 验证边界：能力与聊天判定、模型测试并发、独立聊天任务及工具调用边界按本版自动化用例核对。本次自动验收不含真实商业上游对话、手机冷启动或播放实测。

- IPTV 第三方许可：[corresponding-source-20261125.tar.gz](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz)、[corresponding-source-20261125.tar.gz.sha256](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.200/corresponding-source-20261125.tar.gz.sha256)。

</details>

<details>
<summary>0.32.199（2026-11-30）</summary>

发布日期：2026-11-30

本次更新：

1. 简化大肥鱼人格设置：创建多张人格卡，选择一张供所有聊天模型统一使用，切换模型不再改变人格。
2. 修复人格设定与助手默认提示冲突，优化多轮工具调用时的人格传递，保留已有的人格卡片。
3. 优化模型选择显示：已选聊天模型和生图模型使用红色加粗文字，选择状态更清楚。
4. 新增手动添加模型：在站点模型配置中填写模型 ID，复用令牌管理已保存的 API 地址与 Key，无需先拉取模型列表，继续使用现有测试、协议选择和聊天流程。

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.199.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.199/LINUXDO_XIAOZHUSHOU-v0.32.199.apk)

- versionCode：`345`

- 大小：`104,342,148 bytes`（约 `99.51 MiB`）

- APK SHA-256：`e21852545eec33431e4cf3f84668dee6f687283bcec02b9319aca9e04bf900c3`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，32 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

- Android 单元测试：3619 项，失败 0、错误 0、跳过 0；Lint 错误 0、致命错误 0、警告 382、提示 22。

- 人格验证范围：本轮回归覆盖全局人格选择、旧模型人格卡片保留与迁移、保存失败/冲突处理，以及多轮工具调用中的人格与系统上下文传递。全部自动化测试通过后才生成本页。

- 聊天与资源：本轮运行完整 Android 单元测试与 Lint；验证仍覆盖既有工具调用、动态资源与播放边界。模拟服务契约不能代替商业模型完整对话或资源连续实播。

- 实时联网与商业模型：本轮未执行生产联网抽样或商业模型端到端对话，不将旧版本结果计入本轮验收。人格最终表现仍受所选模型遵循指令的能力影响。

- 设备与播放：本轮未完成正式 APK 设备、频道、音乐或影片实播验收；设备体验及登录后内容仍需实际验收。

- 原生库与第三方归档：本轮检查正式 APK 的 ARM64 库及其与上一版的字节一致性；复用的 RTMP 对应源码归档重新核对成员、许可证、源码及内外 SHA-256。未将上一版构建或测试结果计作本轮重新运行。

- IPTV 第三方许可：本版本同时提供 [RTMP 对应源码](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.199/corresponding-source-20261125.tar.gz) 与 [SHA-256 校验文件](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.199/corresponding-source-20261125.tar.gz.sha256)，包含 LGPL 组件的本地修补、完整许可和重建替换说明。

</details>

<details>
<summary>0.32.198（2026-11-28）</summary>

发布日期：2026-11-28

本次更新：

1. 重构大肥鱼聊天流程，由当前模型自主判断回答、联网或调用全部资源技能。
2. 优化动态资源搜索、结果筛选和聊天内播放，保留真实失败原因供模型继续处理。
3. 修复工具流式响应误超时、资源结果丢失和旧播放请求覆盖等问题。

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.198.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.198/LINUXDO_XIAOZHUSHOU-v0.32.198.apk)

- versionCode：`344`

- 大小：`104,336,455 bytes`（约 `99.50 MiB`）

- APK SHA-256：`3215de9fe3f0faf06d7a366e948746387086dbc96e379a74587816d75399759c`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，32 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

- Android 单元测试：3602 项，失败 0、错误 0、跳过 0；Lint 错误 0、致命错误 0、警告 382、提示 22。

- IPTV 验证范围：本轮单元契约覆盖断流错误状态、加载重试、最多 3 次自动重连及取消、配置线路、HTTP/HTTPS 与直连策略；自动化测试不等于全部订阅或频道均可播放。

- 全部资源验证范围：本轮单元契约覆盖资源请求中的内容类型与作品名提取、动态目录删除/停用核验、音乐五平台匹配、真实媒体检查与备用源、私人音乐和影院登录会话边界、搜索超时/取消，以及听书排队预算；发布产物另核对私有会话 Provider。

- 大肥鱼流程验证：本轮契约覆盖四类协议的原生工具调用与完整结果配对、同一模型继续处理、技能按需读取、工具预算、流式活动、取消与资源结果保留；默认每轮最多 8 次工具调用，可在设置中调整。站点不支持工具调用时如实报错。

- 普通网页搜索：当前生产 Kotlin 代码在 Windows JVM 上执行两套实时抽样，覆盖 GitHub 官方热门榜、官方文档、天气查询、正文读取、缓存、取消、公开 JSON 读取和技能目录。结果须绑定本轮冻结输入；该验证不等于 Android APP 实测或商业模型完整对话通过。

- 商业模型完整对话：本轮未进行端到端实测；模型选择工具、分析结果和复杂多轮理解的实际效果仍需使用者验收。本轮 SSH-AI 仅作只读流程研究，未修改模块。

- 设备与播放：本轮未完成正式 APK 设备、频道、音乐或影片实播验收；设备体验及登录后内容仍需实际验收。

- 原生库与第三方归档：本轮检查正式 APK 的 ARM64 库及其与上一版的字节一致性；复用的 RTMP 对应源码归档重新核对成员、许可证、源码及内外 SHA-256。未将上一版构建或测试结果计作本轮重新运行。

- IPTV 第三方许可：本版本同时提供 [RTMP 对应源码](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.198/corresponding-source-20261125.tar.gz) 与 [SHA-256 校验文件](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.198/corresponding-source-20261125.tar.gz.sha256)，包含 LGPL 组件的本地修补、完整许可和重建替换说明。

</details>

<details>
<summary>0.32.197（2026-11-26）</summary>

发布日期：2026-11-26

本次更新：

1. 修复部分 IPTV 断流后无法恢复的问题，新增断流自动重连。
2. 优化大肥鱼与全部资源的对接，改进音乐、影视搜索及聊天内播放。
3. 优化资源搜索理解、解析反馈与取消操作，修复部分已知问题。

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.197.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.197/LINUXDO_XIAOZHUSHOU-v0.32.197.apk)

- versionCode：`343`

- 大小：`104,348,154 bytes`（约 `99.51 MiB`）

- APK SHA-256：`525e241479b274b7c09558e5744acf65ed7ad99c0e7a850d42afa09abf85d356`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，32 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

- Android 单元测试：3528 项，失败 0、错误 0、跳过 0；Lint 错误 0、致命错误 0、警告 382、提示 22。

- IPTV 验证范围：本轮单元契约覆盖断流错误状态、加载重试、最多 3 次自动重连及取消、配置线路、HTTP/HTTPS 与直连策略；自动化测试不等于全部订阅或频道均可播放。

- 全部资源验证范围：本轮单元契约覆盖资源请求中的内容类型与作品名提取、动态目录删除/停用核验、音乐五平台匹配、真实媒体检查与备用源、私人音乐和影院登录会话边界、搜索超时/取消，以及听书排队预算；发布产物另核对私有会话 Provider。

- 普通网页搜索：本轮未修改其搜索方案，相关改进暂停；既有单元测试纳入全量回归，但未执行普通联网实时抽样，不作本轮已修复结论。

- 设备与播放：本轮未完成正式 APK 设备、频道、音乐或影片实播验收；设备体验及登录后内容仍需实际验收。

- 原生库与第三方归档：本轮检查正式 APK 的 ARM64 库及其与上一版的字节一致性；复用的 RTMP 对应源码归档重新核对成员、许可证、源码及内外 SHA-256。未将上一版构建或测试结果计作本轮重新运行。

- IPTV 第三方许可：本版本同时提供 [RTMP 对应源码](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.197/corresponding-source-20261125.tar.gz) 与 [SHA-256 校验文件](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.197/corresponding-source-20261125.tar.gz.sha256)，包含 LGPL 组件的本地修补、完整许可和重建替换说明。

</details>

<details>
<summary>0.32.196（2026-11-26）</summary>

发布日期：2026-11-26

本次更新：

1. 移除大肥鱼的 APP 控制功能，保留全部资源搜索与聊天内播放。
2. 改进多轮对话理解与工具选择，优化资源意图识别、作品匹配和联网搜索相关性。
3. 修复搜索分流、无关结果误用及部分网页读取问题，减少答非所问。

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.196.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.196/LINUXDO_XIAOZHUSHOU-v0.32.196.apk)

- versionCode：`342`

- 大小：`104,294,682 bytes`（约 `99.46 MiB`）

- APK SHA-256：`475d755843a7c48c43814cc05275102c49574e2ec4ef808ed20d90f786788335`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，32 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

- Android 单元测试：3427 项，失败 0、错误 0、跳过 0；Lint 错误 0、致命错误 0、警告 381、提示 22。

- IPTV 验证范围：本轮单元契约覆盖配置线路、HTTP/HTTPS 订阅与播放地址、直连请求、资源封面、DNS 与资源入口；自动化测试不等于全部订阅或频道均可播放。

- 联网验证范围：本轮单元契约覆盖 APP 控制退役、旧配置兼容、资源意图与作品匹配、多轮对话理解与工具选择、自然搜索表达、跟进重试、指定站点限制、相关性筛选、长工具结果保留、旧步骤结果复用、来源切换、正文解析及错误处理；公共搜索和各站点的实时可用性仍取决于网络及服务端。

- 实际联网抽样：Windows JVM 完成 4 组公开查询、正文读取、缓存及取消检查；其中 GitHub 热门项目核对官方当日榜单与仓库来源，其余查询检查主题相关性。使用当前生产网络代码，属于电脑端网络模块验证，不代替正式 APK 聊天界面验收。

- 设备与播放：按用户要求，本轮未连接手机，未执行手机安装、聊天界面或频道实播测试；实际设备体验由用户验收。

- 原生库与第三方归档：本轮检查正式 APK 的 ARM64 库及其与上一版的字节一致性；复用的 RTMP 对应源码归档重新核对成员、许可证、源码及内外 SHA-256。未将上一版构建或测试结果计作本轮重新运行。

- IPTV 第三方许可：本版本同时提供 [RTMP 对应源码](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.196/corresponding-source-20261125.tar.gz) 与 [SHA-256 校验文件](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.196/corresponding-source-20261125.tar.gz.sha256)，包含 LGPL 组件的本地修补、完整许可和重建替换说明。

</details>

<details>
<summary>0.32.195（2026-11-26）</summary>

发布日期：2026-11-26

本次更新：

1. 新增 IPTV 电视直播功能，支持频道搜索、切换与收藏。
2. 优化聊天功能与使用体验。
3. 修复了一些已知问题。

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.195.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.195/LINUXDO_XIAOZHUSHOU-v0.32.195.apk)

- versionCode：`341`

- 大小：`104,314,135 bytes`（约 `99.48 MiB`）

- APK SHA-256：`42dd59775b9829a13415d6094361463a0a10a17f506b51a4550f6bdf8ab9815f`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，32 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

- Android 单元测试：3409 项，失败 0、错误 0、跳过 0；Lint 错误 0、致命错误 0、警告 381、提示 22。

- IPTV 验证范围：本轮单元契约覆盖配置线路、HTTP/HTTPS 订阅与播放地址、直连请求、资源封面、DNS 与资源入口；自动化测试不等于全部订阅或频道均可播放。

- 联网验证范围：本轮单元契约覆盖自然搜索表达、跟进重试、公开搜索与本机管理分流、长工具结果保留、主题校验、旧步骤结果复用、来源切换、正文解析及错误处理；公共搜索和各站点的实时可用性仍取决于网络及服务端。

- 实际联网抽样：Windows JVM 与手机 Android shell 各完成 4 组公开查询、正文读取、缓存及取消检查；使用当前生产网络代码，属于网络模块验证，不代替正式 APK 聊天界面验收。

- 设备与播放：本轮尚未记录完整设备验收，安装体验由用户验证。尚未记录本轮抽样频道实播通过。

- 原生库与第三方归档：本轮检查正式 APK 的 ARM64 库及其与上一版的字节一致性；复用的 RTMP 对应源码归档重新核对成员、许可证、源码及内外 SHA-256。未将上一版构建或测试结果计作本轮重新运行。

- IPTV 第三方许可：本版本同时提供 [RTMP 对应源码](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.195/corresponding-source-20261125.tar.gz) 与 [SHA-256 校验文件](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.195/corresponding-source-20261125.tar.gz.sha256)，包含 LGPL 组件的本地修补、完整许可和重建替换说明。

</details>

<details>
<summary>0.32.194（2026-11-26）</summary>

发布日期：2026-11-26

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.194.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.194/LINUXDO_XIAOZHUSHOU-v0.32.194.apk)

- versionCode：`340`

- 大小：`104,306,198 bytes`（约 `99.47 MiB`）

- APK SHA-256：`85ff533f83748f18891d0f3fd9fd7de8128449bd09d6bc4ac928099102daf057`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，32 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

- Android 单元测试：3322 项，失败 0、错误 0、跳过 0；Lint 错误 0、致命错误 0、警告 381、提示 22。

- 聊天验证范围：本轮测试包含流式协议、附件解析、分片缓冲与人格存储契约。网络回复由 MockWebServer 提供；不等于真实商业模型长回复或 Android 手机交互已验证。

- 搜索验证：本轮 Windows JVM 使用聊天产线实现对四个指定公开关键词执行匿名 GET，取得搜索结果并读取正文，核对缓存与请求中取消；不使用用户凭据或浏览器。此记录不等于 Android 手机、所有搜索引擎或任意网络均已通过。

- 内嵌模块：本轮因短剧助手桥接重新构建 Flutter AAR，并执行相关 Flutter/Go 回归；代理原生库也从当前源码重建。源码清单与最终打包字节对应核对。

- 资源与论坛验证：覆盖动态目录、频道别名、播放地址重新解析、取消清理、论坛结果关联和代理认证契约；需要登录的资源站、真实商业模型及 Android 实机播放仍需用户在设备上验证。

- IPTV 第三方许可：本版本同时提供 [RTMP 对应源码](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.194/corresponding-source-20261125.tar.gz) 与 [SHA-256 校验文件](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.194/corresponding-source-20261125.tar.gz.sha256)，包含 LGPL 组件的本地修补、完整许可和重建替换说明。

</details>

<details>
<summary>0.32.193（2026-11-23）</summary>

发布日期：2026-11-23

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.193.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.193/LINUXDO_XIAOZHUSHOU-v0.32.193.apk)

- versionCode：`339`

- 大小：`103,569,621 bytes`（约 `98.77 MiB`）

- APK SHA-256：`c5030232279a139ee53ef7bad0e02daccb35614b53282b00f9b4ce0838ac302d`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，31 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

- Android 单元测试：3060 项，失败 0、错误 0、跳过 0；Lint 错误 0、致命错误 0、警告 370、提示 21。

- 搜索验证：本轮 Windows JVM 使用聊天产线实现对四个指定公开关键词执行匿名 GET，取得搜索结果并读取正文，核对缓存与请求中取消；不使用用户凭据或浏览器。此记录不等于 Android 手机、所有搜索引擎或任意网络均已通过。

- SSH 范围：本轮未修改 SSH，沿用 0.32.191 的 AAR 及既有核验；不将旧版 SSH 测试计入本轮新增验证。

</details>

<details>
<summary>0.32.192（2026-11-23）</summary>

发布日期：2026-11-23

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.192.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.192/LINUXDO_XIAOZHUSHOU-v0.32.192.apk)

- versionCode：`338`

- 大小：`103,558,444 bytes`（约 `98.76 MiB`）

- APK SHA-256：`ec2d74d220af385c3c4d2361a71422b29525e70e0620e3c0fa22cbede10430c7`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，31 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

- Android 单元测试：3038 项，失败 0、错误 0、跳过 0；Lint 错误 0、致命错误 0、警告 370、提示 21。

- 搜索验证：本轮 Windows JVM 使用聊天产线实现对两个指定公开关键词执行匿名 GET，取得搜索结果并读取正文，核对缓存与请求中取消；不使用用户凭据或浏览器。此记录不等于 Android 手机、所有搜索引擎或任意网络均已通过。

- SSH 范围：本轮未修改 SSH，沿用 0.32.191 的 AAR 及既有核验；不将旧版 SSH 测试计入本轮新增验证。

</details>

<details>
<summary>0.32.191（2026-11-23）</summary>

发布日期：2026-11-23

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.191.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.191/LINUXDO_XIAOZHUSHOU-v0.32.191.apk)

- versionCode：`337`

- 大小：`103,524,668 bytes`（约 `98.73 MiB`）

- APK SHA-256：`d074fee284384f3c51a09aa25f19894b5042b83c972cb09f19b7a24c215adfcd`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，31 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

</details>

<details>
<summary>0.32.190（2026-11-22）</summary>

发布日期：2026-11-22

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.190.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.190/LINUXDO_XIAOZHUSHOU-v0.32.190.apk)

- versionCode：`336`

- 大小：`103,490,325 bytes`（约 `98.70 MiB`）

- APK SHA-256：`1a9ca1a64d148992b53695741675615a899613e3615fe884f4d8049557215032`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，31 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

</details>

<details>
<summary>0.32.189（2026-11-22）</summary>

发布日期：2026-11-22

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.189.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.189/LINUXDO_XIAOZHUSHOU-v0.32.189.apk)

- versionCode：`335`

- 大小：`103,434,224 bytes`（约 `98.64 MiB`）

- APK SHA-256：`d622e73b1d368849b040c56ac1677f1b51048f8e3ddf88f956e76b6a5934b0ae`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，31 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

</details>

<details>
<summary>0.32.188（2026-11-22）</summary>

发布日期：2026-11-22

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.188.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.188/LINUXDO_XIAOZHUSHOU-v0.32.188.apk)

- versionCode：`334`

- 大小：`103,445,325 bytes`（约 `98.65 MiB`）

- APK SHA-256：`1f564bebf69bd45c3aa14f0446bd804dbd40912248bba82ea35fb064bee11962`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，31 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

</details>

<details>
<summary>0.32.187（2026-11-22）</summary>

发布日期：2026-11-22

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.187.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.187/LINUXDO_XIAOZHUSHOU-v0.32.187.apk)

- versionCode：`333`

- 大小：`103,412,524 bytes`（约 `98.62 MiB`）

- APK SHA-256：`0ae58bd64692faae820ca76a0299ba7d774876a7c88e7d9f6184ee36ceb4b8ea`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，31 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

</details>

<details>
<summary>0.32.186（2026-11-22）</summary>

发布日期：2026-11-22

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.186.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.186/LINUXDO_XIAOZHUSHOU-v0.32.186.apk)

- versionCode：`332`

- 大小：`103,454,906 bytes`（约 `98.66 MiB`）

- APK SHA-256：`ee104da515cae49e58a1743807b62524efcefae1fc71d4eeece2807a1d4828bc`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，31 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

</details>

<details>
<summary>0.32.185（2026-11-21）</summary>

发布日期：2026-11-21

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.185.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.185/LINUXDO_XIAOZHUSHOU-v0.32.185.apk)

- versionCode：`331`

- 大小：`103,360,821 bytes`（约 `98.57 MiB`）

- APK SHA-256：`27a3ce48e9c5f9b915f201964fb24ed1019419feadca2cea84f345454ee3a9e2`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，31 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

</details>

<details>
<summary>0.32.184（2026-11-20）</summary>

发布日期：2026-11-20

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.184.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.184/LINUXDO_XIAOZHUSHOU-v0.32.184.apk)

- versionCode：`330`

- 大小：`101,012,616 bytes`（约 `96.33 MiB`）

- APK SHA-256：`c6e72b23f64c5e6c1b545e7199a290da7346404666a75f969853677aacb229cb`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，31 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

</details>

<details>
<summary>0.32.183（2026-11-20）</summary>

发布日期：2026-11-20

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.183.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.183/LINUXDO_XIAOZHUSHOU-v0.32.183.apk)

- versionCode：`329`

- 大小：`101,010,560 bytes`（约 `96.33 MiB`）

- APK SHA-256：`e0bf2d95fc611548f1274acffbbd598347ebd78fea39eefc1e299347779a070e`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，31 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

</details>

<details>
<summary>0.32.182（2026-11-20）</summary>

发布日期：2026-11-20

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.182.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.182/LINUXDO_XIAOZHUSHOU-v0.32.182.apk)

- versionCode：`328`

- 大小：`101,008,908 bytes`（约 `96.33 MiB`）

- APK SHA-256：`c9c76129abb7549d66fe191d83702cd265963efdb7939bc1eb36b4e338cddfc5`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，31 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

</details>

<details>
<summary>0.32.181（2026-11-19）</summary>

发布日期：2026-11-19

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.181.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.181/LINUXDO_XIAOZHUSHOU-v0.32.181.apk)

- versionCode：`327`

- 大小：`100,991,007 bytes`（约 `96.31 MiB`）

- APK SHA-256：`9f986e5814ae21a4622f5d53d0d0090c8e0b2b23ca6913f4556e6f0d55436abf`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，31 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

</details>

<details>
<summary>0.32.180（2026-11-18）</summary>

发布日期：2026-11-18

- 文件：[`LINUXDO_XIAOZHUSHOU-v0.32.180.apk`](https://github.com/aweijll/LINUXDO_XIAOZHUSHOU/releases/download/v0.32.180/LINUXDO_XIAOZHUSHOU-v0.32.180.apk)

- versionCode：`326`

- 大小：`100,967,404 bytes`（约 `96.29 MiB`）

- APK SHA-256：`7f3e1dd34c0558b8058190c8ac102924144009f04e00f6f2dfb8cca79ae09add`

- 签名方案：V2＋V3 验签通过，沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`，31 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

</details>

<details>
<summary>0.32.179（2026-11-15）</summary>

发布日期：2026-11-15

- 文件：`LINUXDO_XIAOZHUSHOU-v0.32.179.apk`

- versionCode：`325`

- 大小：`100,961,856 bytes`（约 `96.28 MiB`）

- APK SHA-256：`ae861d49a6091341e8674b57a392062638f0c9fe3dfd88201bfa1b19349191a5`

- 签名方案：V2＋V3 验签通过；沿用原证书

- 签名证书 SHA-256：`0719efd57fa6103351bbf645ee57d685be0fd7f4265d17f0ee608c3e1c12f07d`

- 包名：`com.jxbp.aihub`

- 架构：仅 `arm64-v8a`；31 个原生库通过 16 KiB 对齐检查

- 系统要求：Android 8.0（API 26）及以上

</details>
