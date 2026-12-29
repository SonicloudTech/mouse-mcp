# Security Policy / 安全策略

## Reporting / 报告方式

Please report suspected vulnerabilities **privately** to [xu_heng_yu@sinicloud.com](mailto:xu_heng_yu@sinicloud.com) — do not open a public issue. We aim to acknowledge a report within 3 business days and to ship a fix within 30 days of confirmation, coordinated with the reporter. Reporters who wish to be credited are named in the advisory.

请通过 [xu_heng_yu@sinicloud.com](mailto:xu_heng_yu@sinicloud.com) **私下**报告疑似漏洞，不要公开开 issue。我们会在 3 个工作日内确认收到，并在确认后 30 天内与报告者协同发布修复。希望署名的报告者会在公告中被致谢。

## Advisories / 安全公告

### UMOUSE-MCP-2026-001 — Sinicloud streaming ASR sent live microphone audio and the access token over plain `ws://`

| | |
|---|---|
| Fixed in / 修复版本 | **v0.1.2** (2026-12-29) |
| Severity / 严重程度 | **Medium / 中** |
| Credit / 署名 | Liam Giannini ([@Liam-G](https://github.com/Liam-G)), webcracy.ch — privately reported, 2026-12 |

**Affected / 受影响范围**

- Legacy ZIP release v0.1.0 (`umouse-mcp-os-win-x64-0.1.0.zip`) on Windows.
- Any Windows build from source at v0.1.0 or v0.1.1 (legacy or shared-v2 runtime) with the `sinicloud` provider active — it is the Windows default for the legacy ZIP/source — and credentials configured.
- 旧版 ZIP 发布包 v0.1.0（Windows）。
- 在 v0.1.0 / v0.1.1 源码基础上于 Windows 构建的任何版本（legacy 或 shared-v2 运行文件），只要启用了 `sinicloud` provider（旧版 ZIP / 源码在 Windows 上的默认值）并配置了凭据。

**Not affected / 不受影响**

- MCPB 0.1.1: its launcher only permits the `disabled` and `windows-speech` providers, and the bundle contains no cloud credentials.
- Non-Windows defaults (`disabled`) and the local providers `windows-speech` / `whisper-cpp`.
- Long-lived credentials: `apiSecret` never leaves the machine, and `appId` / `apiKey` are only sent over HTTPS in the token request.
- MCPB 0.1.1：启动器仅允许 `disabled` 与 `windows-speech`，包内不含云端凭据。
- 非 Windows 平台的默认值（`disabled`）以及本地 provider `windows-speech` / `whisper-cpp`。
- 长期凭据：`apiSecret` 不出本机，`appId` / `apiKey` 仅在取令牌的 HTTPS 请求中发送。

**Summary / 概述**

The `sinicloud` streaming provider opened its WebSocket to `ws://openapi.sinicloud.com/talentStreamAsr` — an unencrypted connection — and accepted any `ws://` URL. Live microphone audio (16 kHz / 16-bit / mono PCM) and the platform access token (sent as the `X-SC-Authorization` query parameter, valid for two hours) therefore travelled in clear text over the same socket, and the recognised text came back over the same unauthenticated channel.

`sinicloud` 流式识别默认经未加密的 `ws://openapi.sinicloud.com/talentStreamAsr` 建立 WebSocket，且接受任意 `ws://` 地址。实时麦克风音频（16k/16bit/mono PCM）与平台访问令牌（以 `X-SC-Authorization` 查询参数发送，有效期两小时）因此以明文经同一连接传输，识别结果文本也经同一未认证通道返回。

**Impact / 影响**

An attacker on the network path between the user and the platform — for example on the same open Wi-Fi — could listen to dictated speech, read the access token and use the ASR quota for up to two hours, or alter the returned transcription. Altered text is either returned to the MCP client (agent) as the dictation result or typed into the currently focused window (cursor dictation). Exploitation requires an on-path position and an active `sinicloud` dictation session.

处于用户与平台之间网络路径上的攻击者（例如同一开放 Wi-Fi）可以窃听口述内容、读取访问令牌并在最长两小时内冒用识别额度，或篡改返回的识别文本。被篡改的文本会作为听写结果返回给 MCP 客户端（智能体），或被打进当前前台焦点窗口（光标听写）。利用前提是在路位置以及正在进行的 `sinicloud` 听写会话。

**Fix / 修复（v0.1.2）**

- The default stream URL is `wss://openapi.sinicloud.com/talentStreamAsr`; the platform endpoint accepts TLS.
- `wss://` is always allowed. `ws://` is allowed only for loopback hosts (`localhost`, `127.0.0.0/8`, `::1`) so local mocks and development setups keep working; any other `ws://` URL is rejected with `sinicloud_stream_url_invalid` **before** an access token is requested. The same check runs on the token-refresh reconnect path.
- The legacy plaintext platform URL that v0.1.0 wrote into existing `sinicloud_asr.json` files is upgraded to `wss://` automatically, so existing installations switch to TLS without any configuration change.
- Regression tests cover the URL policy, rejection before the token request, the reconnect path and the automatic upgrade.
- 默认流地址为 `wss://openapi.sinicloud.com/talentStreamAsr`（平台端点已支持 TLS）。
- `wss://` 一律放行；`ws://` 仅允许回环主机（`localhost`、`127.0.0.0/8`、`::1`），以便本机 mock 与联调继续可用；其余 `ws://` 地址在请求访问令牌**之前**即以 `sinicloud_stream_url_invalid` 拒绝。换令牌重连路径执行同样的检查。
- v0.1.0 写入既有 `sinicloud_asr.json` 的明文平台地址会自动升级为 `wss://`，已有安装无需改动配置即切换到 TLS。
- 回归测试覆盖地址准入策略、取令牌前拒绝、重连路径与自动升级。

**Workarounds if you cannot upgrade / 无法升级时的临时缓解**

- Set `"streamUrl": "wss://openapi.sinicloud.com/talentStreamAsr"` in `<data-dir>/sinicloud_asr.json`, or set `UMSDK_ASR_ENDPOINT=wss://openapi.sinicloud.com/talentStreamAsr`.
- Or switch to a local provider (`UMSDK_ASR_PROVIDER=windows-speech`) or disable dictation (`disabled`).
- 在 `<数据目录>/sinicloud_asr.json` 中设置 `"streamUrl": "wss://openapi.sinicloud.com/talentStreamAsr"`，或设置环境变量 `UMSDK_ASR_ENDPOINT=wss://openapi.sinicloud.com/talentStreamAsr`。
- 或改用本地 provider（`UMSDK_ASR_PROVIDER=windows-speech`），或关闭听写（`disabled`）。

**Note on the token in the URL / 关于令牌置于 URL**

The platform's streaming endpoint requires the access token as a query parameter. Over TLS the query string is no longer visible on the network path, but it may still appear in server-side or proxy access logs; the token is short-lived (two hours). Moving it to a request header would require a platform-side change.

平台流式端点要求以查询参数携带访问令牌。经 TLS 后查询串不再暴露于网络路径，但仍可能出现在服务端或代理的访问日志中；令牌有效期短（两小时）。改为请求头携带需要平台侧配合调整。
