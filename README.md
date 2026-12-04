# NAME-EVIDENCE-2 — what backs the name, and what does not

**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

Sealed evidence bundle: `name-evidence-2-2026-12-04`.

- OMEGA seal: **OMEGA-000001920** (ALLOWED)
- Merkle root: `None`

## Verify

```bash
cd bundle
python3 -I verify_name_offline.py .
```

The verifier imports no CAIN code. A seal certifies re-verification at sealing time; it is not an
external review. See `bundle/LIMITATIONS.md` and `bundle/MANIFEST.json`.
