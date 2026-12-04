# e181-compounding-chains-2026-11-24

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000159 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-24T19:47:50Z |
| Merkle root | `b07d8984f330e45c4fdd7d03d6aeb4f91dc1a0bd940c6c32102b34ff55c33440` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **see the bundle report** |
| Files | 10 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e181-compounding-chains-2026-11-24/`.

## Contents

- `ANALYSIS.json`
- `E181_REPORT.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PREREGISTRATION.json`
- `PREREGISTRATION_FREEZE.json`
- `SALTS.json`
- `SIGNATURE.json`
- `sealed_rows.jsonl`
- `verify_e181_offline.py`
