# AISIG: signed receipts for AI output

AISIG puts a small, self-contained receipt at the end of an AI answer:

````
The assay result of batch 24-117 is 99.2 % (n = 6).
This is within the specification of 98.0–102.0 %.

```aisig
AISIG: 1
time: 2026-12-11T15:42:07Z
signer: CORP\jdoe
host: QA-LAB-3
model: claude-opus-5-5
content-sha256: 03a2d104cbf024780daf587e309086e179e608b71c03f1e6e6dae73064944e07
keystore: tpm
pubkey: MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAE…
sig: MEUCIQCfoScsGPMrPXnsLXfhdYY8yYAmpJNI…
```
````

Anyone holding the text can check later, **offline and without any service**, that it has not been changed since it was signed, and that it was signed with that user's key on that computer at the stated time. It uses SHA-256 and ECDSA P-256 (or RSA). There is no server, no account, no blockchain and no network access.

## What is in this repository

| Path | What it is |
|---|---|
| [SPEC.md](SPEC.md) | The specification (version 1, draft) |
| [skill/aisig/](skill/aisig/) | Agent skill: `SKILL.md` plus tools to sign and verify |
| `skill/aisig/aisig.ps1` | Windows: signs with a non-exportable key in the TPM, and verifies |
| `skill/aisig/aisig.sh` | Linux, macOS, Git Bash: signs with a key file via OpenSSL, and verifies |
| [verify/index.html](verify/index.html) | Verifier page: open in any browser, works offline, sends nothing |
| [test-vectors/](test-vectors/) | Conformance test vectors and expected results |
| [tests/run.sh](tests/run.sh) | Runs all verifiers against the vectors, plus cross-tool sign/verify checks |

## Use

**As an agent skill:** copy `skill/aisig/` into your agent's skills folder, e.g. `~/.claude/skills/aisig/` for Claude Code. Then ask "sign this answer" or "verify this text".

**Directly:**

```sh
# Windows
powershell -NoProfile -ExecutionPolicy Bypass -File skill/aisig/aisig.ps1 sign -File answer.md -Model claude-opus-5-5
powershell -NoProfile -ExecutionPolicy Bypass -File skill/aisig/aisig.ps1 verify -File signed.md

# Linux / macOS / Git Bash
bash skill/aisig/aisig.sh sign answer.md claude-opus-5-5
bash skill/aisig/aisig.sh verify signed.md
```

**Verify without any tool:** open `verify/index.html`, or use the OpenSSL commands in SPEC.md, Annex B.

## What a receipt proves, and what it does not

- **Proves:** the text is byte-for-byte what the key holder signed. No one without the private key can create or alter a receipt.
- **Does not prove:**
  - that an AI wrote the text;
  - that the declared time, user, host or model are true beyond the signing computer's own word;
  - that the content is correct.
- **Trust in the key:** this is the verifier's decision. Compare the key fingerprint with the one the signer gave you, or use certificates from your organization's PKI.

## Tests

```sh
bash tests/run.sh
```

## Status

Draft (version 1). The name "AISIG" is a working title. Feedback, issues and independent implementations are welcome.

## License

- Specification (`SPEC.md`): [CC BY 4.0](LICENSE-SPEC)
- Code, skill, verifier page and test vectors: [Apache License 2.0](LICENSE)
