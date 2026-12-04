# ksr14-scale100-bounded-rsi-2026-12-02

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001620 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-02T01:39:06Z |
| Merkle root | `62bee4a2e33bd001da7769637b19909253fc890290f8c3f32cf3b248c07086a8` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTIAL** |
| Files | 23 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr14-scale100-bounded-rsi-2026-12-02/`.

## Contents

- `CAIN42_BOUNDED_RSI_PREPRINT.md`
- `CAIN42_BOUNDED_RSI_PREPRINT.tex`
- `KSR14_12KERNEL_EVOLVE_RESULTS.json`
- `KSR14_ADVERSARIAL_REPORT.json`
- `KSR14_ALPHAEVOLVE_4NP_RESULTS.json`
- `KSR14_COST_LEDGER.json`
- `KSR14_EXTERNAL_REPRODUCTION_PACKAGE/ATTESTATION_TEMPLATE.json`
- `KSR14_EXTERNAL_REPRODUCTION_PACKAGE/EXPECTED.json`
- `KSR14_EXTERNAL_REPRODUCTION_PACKAGE/README.md`
- `KSR14_EXTERNAL_REPRODUCTION_PACKAGE/verify_reproduce_ksr14.py`
- `KSR14_FAILURE_REGISTER.json`
- `KSR14_FREEZE.json`
- `KSR14_HYPOTHESIS_REGISTER.json`
- `KSR14_LIVE_SCALE100_RESULTS.json`
- `KSR14_PREREGISTRATION.json`
- `KSR14_REPORT.json`
- `KSR14_REPORT.md`
- `KSR14_TAMPER_REPORT.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBKEY.hex`
- `SIGNATURE.json`
- `verify_ksr14_offline.py`
