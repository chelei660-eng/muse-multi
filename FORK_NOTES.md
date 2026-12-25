# Muse多开（精简版）改版说明

基于开源项目 [ldjx7/multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager)（叠号，Apache-2.0，v0.9.15，Tauri 2）改版。原作者署名与 LICENSE 保留，应用内 GitHub 入口仍指向原项目。占位名「Muse多开」，Bundle ID `com.acv.musemulti`（与原版共存、数据互不覆盖，也意味着旧版账号不会自动迁移过来，需重新登录）。

## 改了什么

- **只留 Muse**：后端 `all_provider_infos()` 只启用 Muse（列表保留仅供已有非 Muse 账号显示名称，数据不删）；`add_account` 后端拒绝新增非 Muse 账号。Hark / Cue / 小豆 / Dot(ChatGPT) / Gemini / Grok / Instinct / 自定义站点 / API·CLI 新成员入口全部隐藏，群聊保留（Muse 账号之间；已有外部成员数据保留但不能新增/管理）。
- **去引流**：赞助横幅/侧栏/顶栏、福利抽奖、公告中心、特别感谢、交流群、原作者云账号登录入口全部隐藏，前端函数首行关停（`FORK_SLIM`），后端接口返回空/报错。
- **换名换标识**：`productName=Muse多开`，`identifier=com.acv.musemulti`，界面品牌字样替换，CSP 移除热更新源 `hotdist:`。
- **构建去闭源**：GitHub Actions 删除 Pro overlay 拉取/应用步骤与 `DIEHAO_SERVER_URL` / `DIEHAO_PRO_PUBLIC_KEY_B64` / `MAAM_RELAY_URL` 注入；删除赞助同步、同步服务器两个 workflow；前端本地扩展加载与 Rust `has_local_extensions` 恒关。

## 防盗号审计（用户硬性要求：有盗号可能性的东西都去掉）

| 面 | 风险 | 处置 | 验证 |
|---|---|---|---|
| 前端热更新 | 服务器下发 JS 在应用内执行，可直接读登录态 | `hot_update::check/apply` 恒返回无/报错；CSP 去 `hotdist:`；前端入口关停 | grep `hot_update` 守卫；构建产物无 hotdist |
| 应用更新 | 下载原作者新包替换应用 | `updater::check_for_updates` 恒报无更新且不发请求；下载安装恒报错；检查更新 UI 删除 | 代码守卫在发请求之前 |
| 远程配置 | 赞助/公告/交流群/特别感谢/站点适配规则远程拉取（可下发链接与规则） | welfare 接口返回空；community/thanks 恒报错；`site_adapters::server_base_url()` 恒 None，只用内置规则 | 同上 |
| 插件/扩展 | Pro 闭源 overlay 注入前后端代码 | workflow 删 overlay 步骤与 secrets；前端扩展 glob 加载清空；build.rs 恒不启用 `has_local_extensions` | workflow grep 无 `pro_overlay`/原作者 secrets |
| 云同步/自建同步/中继 | 把 Cookie/登录态发到服务器/中继 | 命令在 lib.rs 层恒报错（云同步、WebDAV、relay、配置二维码）；自动拉取/推送函数首行返回；启动强制 `auto_sync_enabled=false`；官方服务器 `official_server_url()` 恒 None；官方中继恒 None；`pull_lan_sync_share` 收到 relay 同步串直接报错。**仅局域网直连已按用户要求恢复，见下节** | 命令守卫清单见下；启动强制关配置 |
| 登录态导出 | 复制 Cookie 到剪贴板、导出同步包（含 Cookie） | 「复制 Cookie」按钮删除且命令恒报错；`export_sync_bundle`/`import_sync_bundle` 恒报错。**本地导出登录态功能已直接去掉，无保留项** | grep `data-copy-cookie` 无渲染点 |
| 原作者云账号 | 账号令牌发往原作者服务器，关联设备/权益 | 登录入口隐藏；`account_*` 命令恒报错（登出除外，本地清理保留） | 同上 |
| IM 通道（微信/QQ） | 外部消息通道可远程给账号发指令 | 保存/扫码登录命令恒报错；启动强制所有通道 `enabled=false`；设置入口随桌面 tab 隐藏 | 启动强制关配置 |
| 本地监听 | browser_bridge / 本地 MCP / 本地 API 网关在 127.0.0.1 开端口，本机其他应用/网页可能借道 | 三者原本默认关；启动强制关（含网关 `allow_lan=false`）；改配置命令恒报错；桌面设置 tab（电脑控制/MCP/扩展与通道）隐藏。桥接原本绑 127.0.0.1 且带 token 鉴权，现连开启路径都没有 | storage 默认值 + 启动强制关 |
| 电脑控制/远程控制 | AI 或远程设备执行本机操作 | 启动强制 `computer_use.enabled=false`、`allow_remote_control=false`；设置命令恒报错；MCP 服务器新增/测试恒报错且启动全部禁用 | 同上 |
| 代理池/订阅节点 | 第三方代理能看到连接元数据、可能劫持未加密流量；订阅拉取暴露 | 代理池入口全隐藏；保存代理池/拉订阅/测池命令恒报错。**代价**：不能再用应用内代理池分号分 IP；保留「独立代理」（用户自填自己的代理地址，账号页可填）和系统 VPN。国内连 Muse 若靠应用内代理池，需改用系统级 VPN 或自填独立代理 | UI 入口 grep；命令守卫 |
| sing-box sidecar | 桌面版构建时从 GitHub 下载二进制（版本锁定 1.12.24，**无哈希校验**） | iOS 不用桌面 sidecar（移动端 sing-box 为源码编译进应用）；桌面构建保留下载步骤但代理池已关。风险记录在此，桌面分发前建议加校验或去掉 | `scripts/fetch-sing-box.mjs` |
| 遥测/诊断上报 | 使用统计与日志发往原作者服务器 | 遥测原本默认关；现 `set_telemetry_enabled` 恒关、前端 `trackFeature` 空转、启动强制关；诊断「一键上报」命令恒报错（本地预览/导出脱敏日志保留，不出本机） | observability 守卫 |
| 数据上报接口 | 福利/赞助/社区/community.json/thanks.json 拉取 | 全部恒空/恒报错，见上 | 同上 |

命令层恒报错清单（`src-tauri/src/lib.rs`，共 41 个）：copy_account_cookie、add_custom_provider、update_local_mcp_server、update_browser_bridge_config、save_im_channel、start/poll_wechat_ilink_qr_login、update_cloud_sync_config、export/import_cloud_sync_config、update_webdav_auto_sync、export/import_sync_bundle、start_relay_sync_share、test/push/pull_webdav_sync、test/push/pull_cloud_sync、self_hosted_sync_*（登出除外）、account_*（登出除外）、submit_diagnostic_report、upsert_external_agent、fetch_openai_models、save_proxy_pool、fetch_subscription_nodes、test_proxy_pool、update_relay_proxy_settings、upsert/test_mcp_server、update_computer_use_settings。局域网同步命令已恢复：start_lan_sync_share、stop_lan_sync_share、pull_lan_sync_share、scan_sync_qr_code，新增 preview_lan_sync_share / confirm_lan_sync_import / cancel_lan_sync_import（接收端预览确认）。

## 本地存储（如实报告）

- 登录 Cookie 在每账号独立的 `WKWebsiteDataStore`（iOS 系统容器，应用沙盒内），协议模式从该容器读 Cookie 直连 Muse。
- 账号元数据/聊天/设置在应用沙盒 SQLite `accounts.db`，payload 为**明文 JSON**（无 SQLCipher 加密）；旧版 `accounts.json` 同理。iOS 沙盒与设备锁是主要防线，越狱/备份提取可读。未做钥匙串存储（原项目即如此，本版未改）。
- 同步包文件导出/导入仍禁用，不产生含登录态的文件；仅局域网同步在内存中生成 AES-GCM 密文直连传输。

## 域名清单（全仓硬编码，分类）

**Muse/Meta 官方必需保留**：muse.ai、www.muse.ai、app.muse.ai（登录/聊天/额度）、vm.metaaivm.com、us-east.metaaivm.com、app.meta-agents-apps.workers.dev（Muse 后端）、meta.com、www.meta.com、meta.ai、www.meta.ai、l.meta.ai、auth.meta.com、accountscenter.meta.com（Meta 账号体系）、facebook.com、www.facebook.com、instagram.com、www.instagram.com、threads.net、messenger.com、whatsapp.com、oculus.com、fb.com、fbsbx.com、fbcdn.net、metaaiusercontent.com、x.s.metaaiusercontent.com（登录回调/媒体域名白名单）、appleid.apple.com、idmsa.apple.com（Apple 登录）、youtube.com、youtube-nocookie.com（嵌入白名单）。

**已切断/不可达**（代码残留但入口与命令已关）：api.diehao.top、ldjx7.dpdns.org（原作者服务器）、github.com、api.github.com、raw.githubusercontent.com（更新/社区/鸣谢拉取；应用内 GitHub 按钮为手动打开原项目页，属署名保留）、gist.github.com、gist.githubusercontent.com（Gist 同步）、dav.jianguoyun.com（WebDAV 示例）、t.me、q1.qlogo.cn（交流群）、ilinkai.weixin.qq.com、api.sgroup.qq.com、sandbox.api.sgroup.qq.com、bots.qq.com（IM 通道）；其他平台：chatgpt.com、auth.openai.com、chat.openai.com、codex-cloud-backend.chatgpt.com、sub.chatgpt.com、sdmntpr.oaiusercontent.com、app.hark.com、hark.com、cdn.hark.com、cue.im、www.cue.im、api.manus.im、manus.im、www.manus.im、cdn.manus.im、files.cue.ai、evil-manus.im（测试）、doubao.com、www.doubao.com、accounts.doubao.com、api-normal.doubao.com、cdn.doubao.com、gemini.google.com、accounts.google.com、lh3.googleusercontent.com、googleusercontent.com、www.gstatic.com、content-push.googleapis.com、x.com、grok.com、claude.ai、chat.deepseek.com、kimi.moonshot.cn、app.instinct.com、login.microsoftonline.com（其他平台登录）；外部 API 预置：api.openai.com、api.deepseek.com、openrouter.ai、generativelanguage.googleapis.com；api.notion.com、slack.com、connect.pipedream.com（OAuth 测试夹具/白名单）。

**用户自填/用户触发保留**：独立代理地址（用户填）、translate.googleapis.com（点翻译才发文本给 Google）、ipinfo.io、api.ipify.org、ip-api.com、cp.cloudflare.com、connectivitycheck.gstatic.com（测代理时查出口 IP/连通性）、cloudflare-dns.com、dns.google、dns.alidns.com（协议模式 DoH 解析）、html.duckduckgo.com（桌面工具搜索，电脑控制已关、不可达）。其余 example.com 等为测试夹具，schemas.openxmlformats.org、www.w3.org、json-schema.org 为格式命名空间，musespace.localhost 为本地 scheme。

## 保留了什么

Muse 多账号隔离登录（网页+协议模式）、额度同步、群聊（并行/评审/A2A）、旁聊、笔记本、Prompt 模板、一键群发、独立代理（自填）、Cookie 导入（把自己的 Cookie 粘进应用，入站非出站）、本地诊断日志预览/导出、翻译、局域网扫码同步（同 WiFi 直连，见下节）。

## 已知风险 / 未验证

- Rust 侧未编译验证（本机无 cargo）；前端 `npm run build` 已通过。首次 GitHub Actions 构建可能暴露 Rust 编译错误，需看日志修。
- 未真机验证：登录、额度、群聊在 iOS 包上是否正常，要装机后测。
- 协议模式是逆向 Muse 私有协议，Muse 改版可能失效；多账号本身也可能触发平台风控，与原版相同。
- 桌面版 sing-box 下载无哈希校验（见上）；iOS 不受影响。
- 本地数据库明文（见上）。

## 后续打包步骤（GitHub Actions iOS 未签名包）

1. 把本仓库推到你自己的 GitHub 仓库（不要设任何原作者相关 secrets；Android 签名 secrets 可选）。
2. 打 tag `v*` 或手动触发 Release workflow，`ios` job 在 macos-15 上构建未签名 IPA（`account-manager-ios-unsigned.ipa`）。
3. 下载 IPA，用 Sideloadly / SideStore / AltStore 配自己的 Apple ID 自签装到 iPhone（iOS 17+；免费签名 7 天续签）。
4. 首次打开逐项验：新增 Muse 账号登录、额度显示、发消息、建群聊；确认无赞助/福利/云同步入口；局域网同步双机实测（见下节注意事项）。

## 局域网扫码同步（2026-12-25 按用户要求恢复，仅此一条）

### 原版机制审计结论

- **传输加密**：明文 HTTP，但包体是 AES-256-GCM 密文（PBKDF2-HMAC-SHA256 12 万次从口令派生密钥，随机 salt/nonce）。问题在口令强度：原版默认自动生成 **6 位数字 PIN**（仅 90 万种）且 PIN 明文含在二维码里；同 WiFi 攻击者嗅探到密文后可离线爆破 PIN 解密。请求头里的 `X-Sync-Token` 是 `sha256(端口:口令)` 截断，明文传输，嗅探到即可冒充拉取（原版允许最多拉 3 次）。
- **配对鉴权**：无发送端确认；知道地址+口令（或嗅探到 token）的同局域网设备可抢先拉取；错误 token 5 次后关闭分享；有效期 3 分钟。
- **监听面**：手动开启才监听，绑 `0.0.0.0` 随机端口；超时（180 秒）、拉满次数、手动停止或关闭弹窗时关闭，不常驻。
- **内容范围**：原版打包全部平台账号+Cookie、群聊、外部 API 成员、自定义站点、笔记、模板，可选代理池与全量配置（MCP/网关/IM 等）。

### 恢复时补的短板

1. **强随机密钥**：后端忽略前端传入的口令，每次生成 128-bit 随机密钥（`generate_lan_passphrase`），只含于二维码/同步串；嗅探密文无法离线爆破，嗅探 token 也反推不出密钥。
2. **一次性拉取**：成功拉取 1 次立即关监听（原版 3 次）；有效期 3 分钟（代码层钳制 ≤5 分钟）；错误尝试 5 次关闭（保留）；token 常量时间比较；只接受局域网/本机来源 IP。
3. **只同步 Muse**：发送打包后与接收解密后各过滤一次——只留 Muse 账号及其 Cookie 与 Muse 群聊，外部 API 成员/其他平台/笔记/模板/代理/应用配置全部剔除，账号上的代理字段清零；前端账号选择器也只列 Muse。
4. **接收端确认**：扫码/拉取先走 `preview_lan_sync_share`（拉取解密只预览，包缓存在内存 5 分钟），界面弹窗显示将导入几个账号、新增/覆盖各几个、账号名，用户确认才 `confirm_lan_sync_import` 导入，取消即清缓存。
5. **发送端界面**：显示「正在分享 N 个 Muse 账号（含 M 个登录态）」、约 3 分钟/仅拉取 1 次、取消分享按钮；去掉口令输入框与中继开关。
6. **入口收敛**：同步弹窗只有「扫码 / 局域网」一项（云端自动同步、加密备份文件 tab 删除，全量/代理开关删除）；入口在桌面顶栏、移动端「+」菜单与「我」页，名称「局域网同步」。relay 同步串在前端与后端双重拒绝。
7. **iOS 权限**：`Info.ios.plist` 补 `NSLocalNetworkUsageDescription` 与 `NSCameraUsageDescription`（原只有相册）；macOS `Info.plist` 补本地网络说明。

### 残留风险

- 二维码/同步串本身就是钥匙：被拍照、截图外发等于把账号送人，界面已提示勿外发；3 分钟窗口内同 WiFi 且拿到二维码的人可抢先拉取（拉完即失效，发送端会发现对方拉不到）。
- 明文 HTTP 传输密文：同 WiFi 嗅探只能拿到 AES-GCM 密文与 token 哈希，无法解密；但能看到同步发生的元数据（两台设备 IP、包大小）。
- 接收端导入的登录态可信度取决于发送端设备本身；预览确认只能防误导入，防不了被攻陷的发送端。
- Rust 未编译验证（本机无 cargo），前端 `npm run build` 已通过；局域网同步未真机双机验证。

### 真机验证注意

- 两台设备同一 WiFi；首次同步 iOS 会弹「本地网络」权限，必须允许（拒绝后需去系统设置里打开）；扫码需相机权限。
- 路由器若开 AP 隔离/访客网络，设备间不通，同步会超时——换主 WiFi。
- 开着系统 VPN 时局域网直连可能被路由走隧道，失败时先关 VPN 试。
- 验证顺序：A 机开启共享看二维码与账号数 → B 机扫码看预览弹窗（新增/覆盖数）→ 确认导入 → A 机分享应已自动关闭，再扫同一码应失败。
