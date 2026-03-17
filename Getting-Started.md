# Getting Started

<div align="center">

**From zero to patched. 3 minutes.**

Built for [OpenClaw](https://openclawlab.com/) — the open-source AI coding assistant.

</div>

---

## What you need

| | |
|:--|:--|
| **Python** | 3.9 or later |
| **OpenClaw** | Already installed (`openclaw gateway health` should respond) |
| **Permissions** | Write access to OpenClaw's `dist/` directory |

Typical OpenClaw install path: `/usr/local/lib/node_modules/openclaw`

## Install

```bash
git clone https://github.com/lofder/openclaw-gateway-stability-patch.git
cd openclaw-gateway-stability-patch
pip install .
```

<details>
<summary>Don't want to install? Run directly from source.</summary>

```bash
PYTHONPATH=src python3 -m gateway_stability_patch describe
```
</details>

---

## Workflow

<table>
<tr>
<td align="center" width="25%"><h3>1</h3><b>describe</b><br><sub>see what it does</sub></td>
<td align="center" width="25%"><h3>2</h3><b>apply</b><br><sub>patch the files</sub></td>
<td align="center" width="25%"><h3>3</h3><b>check</b><br><sub>verify integrity</sub></td>
<td align="center" width="25%"><h3>4</h3><b>rollback</b><br><sub>undo everything</sub></td>
</tr>
</table>

---

### Step 1 — Look before you touch

```bash
gateway-stability describe
```

Or preview exactly which files would change:

```bash
gateway-stability apply --dry-run \
  --install-root /path/to/gateway/runtime \
  --overlay-root ~/.gateway-stability/overlays/gateway-stability \
  --env-file ~/.gateway-stability/.env
```

---

### Step 2 — Apply

```bash
gateway-stability apply \
  --install-root /usr/local/lib/node_modules/openclaw \
  --overlay-root ~/.gateway-stability/overlays/gateway-stability \
  --env-file ~/.gateway-stability/.env
```

What it does under the hood:

| Step | Action |
|:-----|:-------|
| 1 | Read `package.json` → detect version |
| 2 | OpenClaw version mismatch → refuse |
| 3 | Back up every file it's about to change |
| 4 | Apply patch rules |
| 5 | Write SHA-256 manifest |
| 6 | Add env vars to `.env` |

---

### Step 3 — Verify

```bash
gateway-stability check \
  --install-root /usr/local/lib/node_modules/openclaw \
  --overlay-root ~/.gateway-stability/overlays/gateway-stability \
  --env-file ~/.gateway-stability/.env
```

OK? Run `openclaw gateway health` — should still be green.

---

### Step 4 — Rollback (if needed)

```bash
gateway-stability rollback \
  --install-root /usr/local/lib/node_modules/openclaw \
  --overlay-root ~/.gateway-stability/overlays/gateway-stability \
  --env-file ~/.gateway-stability/.env
```

<details>
<summary>Rollback to a specific backup</summary>

```bash
gateway-stability rollback --backup-tag apply-20260314T171121Z
```
</details>

<details>
<summary>Also remove env vars</summary>

```bash
gateway-stability rollback --remove-env-lines
```
</details>

---

## After patching

- Run `check` after every `openclaw update` — the update may overwrite patched files
- If a future OpenClaw release fixes these issues, remove the patch — don't carry it forever
- `apply` is idempotent: safe to run again after any OpenClaw update
