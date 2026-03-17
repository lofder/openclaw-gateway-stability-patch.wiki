# Troubleshooting

## "Version mismatch" — apply refuses to run

**Symptom:**
```
Detected runtime version X.Y.Z does not match supported version ...
```

**Cause:** The runtime version in `package.json` doesn't match `SUPPORTED_RUNTIME_VERSION`.

**Fix:**
- If you are sure the patch is compatible, add `--allow-unsupported-version`.
- If you upgraded the runtime, follow the [Development Guide](https://github.com/lofder/openclaw-gateway-stability-patch/blob/main/docs/development.en.md) to update the patch rules first.

---

## "check" fails after runtime upgrade

**Symptom:** `check` reports hash mismatches after upgrading the gateway runtime.

**Cause:** The upgrade overwrote the patched `dist/*.js` files with new originals.

**Fix:**
1. Run `rollback` to clean the overlay state.
2. Re-run `apply` to re-patch the new files (if the version is still supported).
3. If the new version is not supported, update `SUPPORTED_RUNTIME_VERSION` and verify the rules still apply.

---

## "regex patch did not match"

**Symptom:** `apply` throws a `ValueError` about a regex pattern not matching.

**Cause:** The target file matched the glob but doesn't contain the expected code. This usually means a new upstream build changed the bundle structure.

**Fix:** This was fixed in v0.1.0 with `detection_anchor`. If you still see it, the anchor itself may need updating. Open an issue with the file name and runtime version.

---

## Env lines not taking effect

**Symptom:** The gateway ignores the `GW_STABILITY_*` variables after `apply`.

**Cause:** The gateway process may not load the `.env` file you specified.

**Fix:**
1. Confirm the gateway's startup script sources the correct `.env` file.
2. Verify with `env | grep GW_STABILITY` in the same shell that starts the gateway.
3. If using systemd/launchd, ensure the env file path is configured in the service definition.

---

## Rollback doesn't restore original behavior

**Symptom:** After `rollback`, the gateway still behaves as if patched.

**Cause:** The `GW_STABILITY_*` env vars may still be set.

**Fix:** Run `rollback --remove-env-lines` to also remove the managed env lines.

---

## "No backup found"

**Symptom:** `rollback` says there are no backups.

**Cause:** Either `apply` was never run, or the overlay root directory was deleted.

**Fix:** The overlay root must contain a `backups/` directory from a previous `apply`. If it was lost, you need to manually restore the original `dist/*.js` files.

---

## Need help?

Open an issue on [GitHub](https://github.com/lofder/openclaw-gateway-stability-patch/issues) with:
- Your runtime version
- The full command you ran
- The full error output
