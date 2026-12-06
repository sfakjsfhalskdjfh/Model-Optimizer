# Qwen University v11 — academic response policy updater

This directory contains the standalone, standard-library Python policy updater for 19 academic tutors and one executive configuration. It reinforces direct, evidence-based teaching and response completeness without removing privacy, safe-use boundaries, or action approvals.

Apply to a separate versioned copy of an existing compatible Qwen University installation:

```sh
python3 academic_policy.py --root PROJECT_DIRECTORY --apply
python3 academic_policy.py --root PROJECT_DIRECTORY
```

The second command verifies all twenty SYSTEM blocks. The updater does not invoke Ollama, download models, or modify external services. Re-register the patched models using the project's installer after review.

The complete local release is separate; no private dataset registry, account information, credentials, operational data, or machine-specific locations are included here. This is a policy-only publication, not the full tutor application.

Local package verification: 20 configurations updated; 73 automated regression tests passed; live inference behavior not tested. These are local package test results, not GitHub CI results.
