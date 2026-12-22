# Agent-666

Agent-666 leads the left-brain mastermind systems for the virtual-coworker program.

## Purpose

This repository uses GitHub's SHA-256 object format and a dedicated account for a focused workspace:

- mastermind-system design;
- left-brain planning;
- reproducible local verification;
- secure GitHub authentication and signed commits.

The repository keeps private keys and passphrases outside the working tree.

The repository uses a dedicated account and protected local key material.

The repository uses a protected local-only secret boundary.

## Verification

Run:

```powershell
pwsh -NoProfile -File tests/Verify-Repository.ps1
```

The test checks required files, safe repository structure, and the absence of secret values.

## Security

Never commit passwords, passphrases, private keys, recovery codes, or real email addresses. Keep credentials in the protected local secret file and use a verified GitHub noreply address for commits.
