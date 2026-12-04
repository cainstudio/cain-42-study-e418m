# e418m-partition-recovery-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** A closed transport refuses the write with zero local rows; recovery restores identity.

| | |
|---|---|
| OMEGA seal | OMEGA-000000567 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T13:29:02Z |
| Merkle root | `b6dda320438dc65e03fea260ac9e85a01293018015c17a515eaafe56e4a71777` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTITION_RECOVERY_CROSS_HOST_RSI_SUPPORTED** |
| Files | 19 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e418m-partition-recovery-2026-11-27/`.

## Contents

- `E418M_ACCEPTANCE_REGISTRY.json`
- `E418M_DEVIATIONS.json`
- `E418M_EXTERNAL_REVIEW_STATUS.json`
- `E418M_FINAL_REPORT.md`
- `E418M_LIMITATIONS.md`
- `E418M_MANIFEST.json`
- `E418M_NEXT_PLAN.md`
- `E418M_OMEGA_SEAL.json`
- `E418M_PREREGISTRATION.json`
- `E418M_PREREGISTRATION_FREEZE.json`
- `E418M_PUBKEY.pem`
- `E418M_PUBLIC_SUMMARY.md`
- `E418M_RUN_REPORT.json`
- `E418M_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e418m_offline.py`
