# Environment Variables

<div align="center">

**Six knobs. One env file. Full control.**

</div>

---

## Why env vars?

The core problem is hardcoded values in places that need to be tunable. 3 seconds might be fine on localhost but not over VPN. 3 retries might be overkill locally but too few on a flaky link.

Env vars let you adapt without rebuilding or re-patching.

---

## All variables

| Variable | Default | Range | When to change it |
|:---------|:--------|:------|:------------------|
| `GW_STABILITY_HANDSHAKE_TIMEOUT_MS` | `8000` | 500 – 30000 | Seeing "handshake timeout" under load |
| `GW_STABILITY_CONNECT_CHALLENGE_TIMEOUT_MS` | `6000` | 500 – 30000 | Seeing "connect challenge timeout" |
| `GW_STABILITY_PRECONNECT_RETRY_ATTEMPTS` | `3` | 0 – 10 | Set to 0 to disable retry |
| `GW_STABILITY_PRECONNECT_RETRY_MIN_DELAY_MS` | `250` | 50 – 5000 | First retry delay |
| `GW_STABILITY_PRECONNECT_RETRY_MAX_DELAY_MS` | `1500` | 100 – 30000 | Delay cap |
| `GW_STABILITY_PRECONNECT_RETRY_BACKOFF` | `2` | 1 – 5 | Multiplier: `min(max, min * backoff^attempt)` |

---

## Profiles

<table>
<tr>
<td width="33%" valign="top">

### Fast LAN

Reliable local network. Just want a safety net.

```bash
HANDSHAKE=5000
CHALLENGE=4000
RETRY=2
MIN_DELAY=100
MAX_DELAY=800
BACKOFF=2
```

</td>
<td width="33%" valign="top">

### Unstable / VPN

Expect delays and transient failures.

```bash
HANDSHAKE=15000
CHALLENGE=12000
RETRY=5
MIN_DELAY=500
MAX_DELAY=5000
BACKOFF=2
```

</td>
<td width="33%" valign="top">

### Max resilience

Rather wait than fail. Production use.

```bash
HANDSHAKE=20000
CHALLENGE=15000
RETRY=8
MIN_DELAY=300
MAX_DELAY=8000
BACKOFF=2
```

</td>
</tr>
</table>

> Above uses shorthand for readability. Real variable names use the `GW_STABILITY_` prefix, e.g. `GW_STABILITY_HANDSHAKE_TIMEOUT_MS=5000`.

To disable retry entirely: `GW_STABILITY_PRECONNECT_RETRY_ATTEMPTS=0`

---

## Verifying

Make sure the gateway process actually sees these variables:

```bash
env | grep GW_STABILITY
```

If they don't show up, your startup script isn't sourcing the right `.env` file.
