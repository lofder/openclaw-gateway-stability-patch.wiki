# Gateway Stability Patch

<div align="center">

<br>

**A gateway should not crash just because it received a request.**

**网关不应该因为收到一个请求就挂掉。**

<br>

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/lofder/openclaw-gateway-stability-patch/blob/main/LICENSE)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/)
[![GitHub release](https://img.shields.io/github/v/release/lofder/openclaw-gateway-stability-patch?color=blue)](https://github.com/lofder/openclaw-gateway-stability-patch/releases)

<br>

**Built for [OpenClaw](https://openclawlab.com/)** — the open-source AI coding assistant.

**专为 [OpenClaw](https://openclawlab.com/) 设计** — 开源 AI 编程助手。

</div>

---

## Why this project exists / 为什么有这个项目

A gateway sits between clients and services. It has two valid responses to any request:

1. **Handle it** — route, process, respond.
2. **Reject it** — bad auth, wrong protocol, over capacity — return an error.

What it must never do is a third thing: **crash because of it.** A robust gateway survives whatever clients throw at it. Malformed packets, slow handshakes, bad timing — the gateway handles them or refuses them cleanly. It never lets a client-side condition take itself down.

OpenClaw's gateway violates this principle. And as of today, **OpenClaw has no official mechanism to fix it.**

网关在客户端和服务之间。对任何请求它有两种正确反应：

1. **处理它** — 路由、处理、响应。
2. **拒绝它** — 认证不对、协议不对、超过负荷——返回错误。

它绝对不应该做第三件事：**因为请求而自己挂掉。** 一个强壮的网关能扛住客户端丢来的任何东西。畸形数据包、握手慢了、时机不对——处理它或者干净地拒绝它。绝不能让客户端侧的状况把自己搞挂。

OpenClaw 的网关违反了这个原则。而截至目前，**OpenClaw 官方没有提供修复手段。**

---

## This is not just us — these are known, open issues / 不只是我们遇到——这些是已知的、未关闭的问题

These are real issues filed on [OpenClaw's GitHub](https://github.com/openclaw/openclaw/issues), by real users, still open:

这些是真实用户在 [OpenClaw GitHub](https://github.com/openclaw/openclaw/issues) 上提的真实 issue，至今未关闭：

<table>
<tr>
<th width="30%">Issue</th>
<th width="70%">What happened</th>
</tr>
<tr>
<td><a href="https://github.com/openclaw/openclaw/issues/46892">#46892</a></td>
<td><b>Handshake timeout 3s too aggressive.</b> Gateway closes connections with code 1000 on busy event loops. Health endpoint still green. CLI commands fail intermittently. Reported workaround: manually patch minified JS files — lost on every upgrade.</td>
</tr>
<tr>
<td><a href="https://github.com/openclaw/openclaw/issues/47931">#47931</a></td>
<td><b><code>DEFAULT_HANDSHAKE_TIMEOUT_MS</code> too aggressive.</b> Spurious disconnects under normal load. Suggested fix: increase to 10s and make configurable. <b>No official fix shipped.</b></td>
</tr>
<tr>
<td><a href="https://github.com/openclaw/openclaw/issues/46097">#46097</a></td>
<td><b>100% failure rate on Raspberry Pi 5.</b> ARM64 CLI init takes 7-8 seconds. The 3-second timeout means <i>every single command fails</i>.</td>
</tr>
<tr>
<td><a href="https://github.com/openclaw/openclaw/issues/45222">#45222</a></td>
<td><b>Intermittent loopback WebSocket failures.</b> Connections on <code>127.0.0.1</code> fail with over 60% failure rate on busy gateways.</td>
</tr>
<tr>
<td><a href="https://github.com/openclaw/openclaw/issues/45560">#45560</a></td>
<td><b>Local gateway CLI handshake fails</b> even though WS challenge is reachable. Gateway probe times out. Gateway is running and healthy.</td>
</tr>
<tr>
<td><a href="https://github.com/openclaw/openclaw/issues/48032">#48032</a></td>
<td><b>node-host exits after disconnect instead of retrying.</b> Gateway disconnects → process exits → no retry. A single transient failure kills the service.</td>
</tr>
<tr>
<td><a href="https://github.com/openclaw/openclaw/issues/24777">#24777</a></td>
<td><b>Retry without backoff.</b> Client retries scope rejection every ~1 second in a tight loop, 600+ attempts over 10 minutes. No exponential backoff, no max-retry limit.</td>
</tr>
</table>

The code even has an environment variable for testing purposes (`OPENCLAW_TEST_HANDSHAKE_TIMEOUT_MS`) — but it's **gated behind `process.env.VITEST`**, making it inaccessible in production. The mechanism to fix this literally exists in the code but is locked behind a test flag.

代码里甚至有一个测试用的环境变量（`OPENCLAW_TEST_HANDSHAKE_TIMEOUT_MS`）——但它被 **`process.env.VITEST` 门控**了，生产环境用不了。修复的机制就在代码里，但被锁在了测试标志后面。

---

## What's actually going wrong / 到底出了什么问题

<table>
<tr>
<td width="50%" valign="top">

### Handshake > 3s? Gateway dies.

Not "rejects with timeout error." Not "closes gracefully." The connection drops silently. No error message, no close code explanation. The client sees "unavailable." The gateway was just slow — a completely normal condition under load.

不是"返回超时错误拒绝"。不是"优雅关闭"。连接默默掉了。没有错误消息，没有关闭码说明。客户端看到"不可用"。网关只是慢了一点——在负载下完全正常的状况。

*Real: [#46892](https://github.com/openclaw/openclaw/issues/46892), [#47931](https://github.com/openclaw/openclaw/issues/47931), [#46097](https://github.com/openclaw/openclaw/issues/46097)*

</td>
<td width="50%" valign="top">

### Challenge response delayed? Gateway dies.

WebSocket opened. Challenge exchange started. Client response slightly delayed under load. Gateway kills the connection. No retry, no configurable window.

WebSocket 打开了。Challenge 交互开始了。客户端响应在负载下稍微慢了。网关杀了连接。不重试，窗口不可配置。

*Real: [#45560](https://github.com/openclaw/openclaw/issues/45560), [#45222](https://github.com/openclaw/openclaw/issues/45222)*

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Loopback closed with 1000? Gateway dies.

Close code 1000 means "normal closure" per RFC 6455. On loopback, this is routine. OpenClaw's `devices` CLI only handles `"pairing required"` for fallback — everything else, including perfectly normal closes, is treated as fatal.

关闭码 1000 按 RFC 6455 意思是"正常关闭"。在 loopback 上这是日常。OpenClaw 的 `devices` CLI 只处理 `"pairing required"` 做 fallback——其他所有情况，包括完全正常的关闭，都被当作致命错误。

*Real: [#45504](https://github.com/openclaw/openclaw/issues/45504), [#45560](https://github.com/openclaw/openclaw/issues/45560)*

</td>
<td width="50%" valign="top">

### One network blip? Gateway dies.

The function that handles connect → handshake → request → response has zero retry. A single DNS hiccup, a port not ready, a firewall blip — same treatment as a permanent failure. Users retry manually and it works. Every time.

负责 连接 → 握手 → 请求 → 响应 的函数没有任何重试。DNS 抖了一下、端口没就绪、防火墙闪了一下——和永久故障同等对待。用户手动重试立刻成功。每次都这样。

*Real: [#48032](https://github.com/openclaw/openclaw/issues/48032), [#24777](https://github.com/openclaw/openclaw/issues/24777)*

</td>
</tr>
</table>

---

## What this tool does / 这个工具干什么

Since OpenClaw hasn't shipped fixes for these issues, we built an overlay tool that patches the gateway to behave the way it should: **handle it or reject it, but don't crash.**

既然 OpenClaw 没有发布这些问题的修复，我们做了一个 overlay 工具来补丁网关，让它按应有的方式工作：**处理它或拒绝它，但不要自己挂掉。**

<table>
<tr>
<th width="50%">Before: crash / 之前：崩</th>
<th width="50%">After: handle or reject / 之后：处理或拒绝</th>
</tr>
<tr>
<td>Handshake > 3s → silent death</td>
<td>Wait up to 8s (configurable), then clean timeout ✅</td>
</tr>
<tr>
<td>Challenge slow → connection killed</td>
<td>Wait up to 6s (configurable), then proper error ✅</td>
</tr>
<tr>
<td>Loopback 1000/1006 → fatal crash</td>
<td>Recognized as normal → local fallback ✅</td>
</tr>
<tr>
<td>Network blip → permanent failure</td>
<td>Retry with backoff, fail cleanly after 3 attempts ✅</td>
</tr>
<tr>
<td><code>VITEST</code>-gated env vars</td>
<td>Unlocked for production use ✅</td>
</tr>
<tr>
<td>Manual edits, lost on <code>openclaw update</code></td>
<td>Repeatable apply/check/rollback ✅</td>
</tr>
</table>

---

## Quick start / 快速开始

```bash
pip install .

gateway-stability apply \
  --install-root /usr/local/lib/node_modules/openclaw \
  --overlay-root ~/.gateway-stability/overlays/gateway-stability \
  --env-file ~/.gateway-stability/.env
```

Idempotent. Safe to re-run after every `openclaw update`.

幂等。每次 `openclaw update` 后安全重跑。

---

## Documentation / 文档

<table>
<tr>
<td width="50%">

**English**

| | |
|:--|:--|
| [Getting Started](Getting-Started) | 3 min setup |
| [Architecture](Architecture) | How it works |
| [Patch Rules](Patch-Rules-Reference) | Each fix explained |
| [Env Variables](Environment-Variables) | Tuning guide |
| [Troubleshooting](Troubleshooting) | Fix issues |

</td>
<td width="50%">

**中文**

| | |
|:--|:--|
| [快速开始](快速开始) | 3 分钟搞定 |
| [架构说明](架构说明) | 怎么实现的 |
| [补丁规则](补丁规则参考) | 每条修复的说明 |
| [环境变量](环境变量) | 调参指南 |
| [常见问题](常见问题) | 解决问题 |

</td>
</tr>
</table>

---

<div align="center">

**Built for [OpenClaw](https://openclawlab.com/) · Pure Python · Zero dependencies · MIT License**

[Repository](https://github.com/lofder/openclaw-gateway-stability-patch) · [Release v0.1.0](https://github.com/lofder/openclaw-gateway-stability-patch/releases/tag/v0.1.0) · [OpenClaw Docs](https://openclawlab.com/en/docs/)

</div>
