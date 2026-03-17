# Patch Rules Reference

Four rules targeting OpenClaw's gateway. Each one plugs a hole we actually hit in production.

---

## Rule 1: Handshake Timeout

OpenClaw's WebSocket handshake timeout is 3 seconds, hardcoded. You can't change it. On a busy machine — running a build, waking from sleep, GC pause — 3 seconds isn't always enough. The client thinks the gateway crashed. The gateway was just slow to shake hands.

**Fix:** Read timeout from `GW_STABILITY_HANDSHAKE_TIMEOUT_MS`. Default 8s. Clamped 500ms–30s.

| | |
|---|---|
| Rule | `handshake-timeout-env` |
| Type | Literal replacement |
| Files | `dist/gateway-cli-*.js` |

---

## Rule 2: Loopback Fallback

OpenClaw's `devices` module has a local fallback path for when the gateway connection fails. But it only kicks in for one specific error: `"pairing required"`. If the connection drops with close code 1000 (normal), 1006 (abnormal), a timeout, or an empty close reason — all common on loopback — it just throws. No fallback. Just a crash report.

**Fix:** Widen the fallback condition. On loopback, 1000/1006/timeout/empty-reason now trigger fallback instead of crashing.

| | |
|---|---|
| Rule | `devices-loopback-widen` |
| Type | Literal replacement |
| Files | `dist/devices-cli-*.js` |

---

## Rule 3: Connect-Challenge Timeout

After the WebSocket opens, there's a connect-challenge exchange. The timeout for this is computed internally, no env var. Under load, the default window is too tight. Result: `"gateway connect challenge timeout"`, connection killed.

**Fix:** Read timeout from `GW_STABILITY_CONNECT_CHALLENGE_TIMEOUT_MS`. Default 6s. Clamped 500ms–30s.

| | |
|---|---|
| Rule | `shared-connect-challenge-timeout-env` |
| Type | Regex replacement |
| Files | `dist/{auth-profiles,config,discord,model-selection,reply}-*.js` |

---

## Rule 4: Pre-Connect Retry

`executeGatewayRequestWithScopes` handles the full connect → handshake → request → response lifecycle. If anything goes wrong during connect — DNS blip, port not ready, firewall hiccup — it fails immediately. No retry. The user retries manually and it works. Every time.

**Fix:** Wrap with exponential-backoff retry. Only transient errors (1006, timeout, connection refused) get retried. Auth failures and protocol errors fail immediately as before.

| | |
|---|---|
| Rule | `shared-preconnect-retry-env` |
| Type | Regex replacement |
| Files | Same as Rule 3 |

**Config:**

| Variable | Default | |
|:---------|:--------|:--|
| `GW_STABILITY_PRECONNECT_RETRY_ATTEMPTS` | `3` | How many times |
| `GW_STABILITY_PRECONNECT_RETRY_MIN_DELAY_MS` | `250` | First wait |
| `GW_STABILITY_PRECONNECT_RETRY_MAX_DELAY_MS` | `1500` | Max wait |
| `GW_STABILITY_PRECONNECT_RETRY_BACKOFF` | `2` | Multiply per attempt |

Retry formula: `delay = min(maxDelay, minDelay * backoff ^ attempt)`
