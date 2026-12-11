<p align="center">
  <img src="docs/images/hero.webp" alt="A chat answer card with a cryptographic seal" width="720">
</p>

<h1 align="center">AISIG</h1>

<p align="center">
  <strong>Signed, self-verifiable receipts for AI answers.</strong><br>
  Offline. No server, no account, no blockchain. Just SHA-256 and a standard signature.
</p>

<p align="center">
  <a href="https://kimbo128.github.io/aisig/"><strong>Open the verifier</strong></a> ·
  <a href="SPEC.md">Specification</a> ·
  <a href="skills/aisig/SKILL.md">Agent skill</a> ·
  <a href="test-vectors/">Test vectors</a>
</p>

<p align="center">
  <a href="LICENSE"><img alt="Code: Apache-2.0" src="https://img.shields.io/badge/code-Apache--2.0-2c3e5c"></a>
  <a href="LICENSE-SPEC"><img alt="Spec: CC BY 4.0" src="https://img.shields.io/badge/spec-CC%20BY%204.0-2c3e5c"></a>
  <img alt="Status: draft v1" src="https://img.shields.io/badge/status-draft%20v1-b06000">
  <img alt="Works offline" src="https://img.shields.io/badge/works-offline-137333">
</p>

---

AI answers get copied into e-mails, reports and tickets, then edited, disputed or quoted out of context. A screenshot proves nothing. **AISIG** adds a small receipt block to the end of an answer. Later, anyone can check that the text is **exactly** what was signed, by **this user on this computer**, with the **declared AI model** and **time**.

## What it looks like

````markdown
Batch 24-117 meets the specification.
Assay: 99.2 % (limits 98.0–102.0 %), n = 6.

```aisig
AISIG: 1
time: 2026-12-11T15:42:07Z
signer: CORP\jdoe
host: QA-LAB-3
model: claude-opus-5-5
purpose: analysis
content-sha256: 9ea56e82d8ed790723b75f4f10321293b451eec0631d1c982cc4c035d1cf5ed3
keystore: file
pubkey: MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEsmHE2zLhFr/wX1L62kfU/4f0Y2iB9MGWA9D0R26WZMhNtmXJVn1v0aXOyJSR0icS9pjjeY+KyZ3M9vzhIT4lqw==
sig: MEUCIE/mHEe8jtHyUaLCljuU7ye7mTBeyn9blIh/xdZX9NjhAiEA3ddA/fH7rwD6lwJUscO/mLrPzXMWIh90kez/wVbypl4=
```
````

This example is real, signed with the public test key. Paste it into the [verifier](https://kimbo128.github.io/aisig/) and you get **VALID**. Change a single character and you get **ALTERED**.

## How it works

<p align="center">
  <img src="docs/images/how-it-works.svg" alt="1 Sign: the answer is hashed and signed on the user's computer, key in the TPM. 2 Share: the receipt travels with the text. 3 Verify: anyone checks offline, result VALID, ALTERED or INVALID." width="100%">
</p>

1. **Sign.** The signing tool normalizes the answer and hashes it with SHA-256. It then signs the hash together with the time, user, computer and model. On Windows the key is created in the **TPM** and cannot be exported, so only this user on this computer can sign with it. The AI model never sees the key.
2. **Share.** The receipt is a plain-text code block. It survives copy and paste, e-mail and Markdown rendering.
3. **Verify.** Anyone recomputes the hash and checks the signature: in the browser, with the skill, or with plain OpenSSL. No service is asked.

## Quick start

### As an agent skill

AISIG follows the open [Agent Skills](https://agentskills.io) format, so it works with any agent that supports skills:

| Agent | Install |
|---|---|
| Claude Code | `/plugin install aisig --marketplace kimbo128/aisig` |
| GitHub Copilot, and others via the GitHub CLI | `gh skill install kimbo128/aisig aisig` |
| Many agents (Cursor, Codex, Gemini CLI, …) | `npx skills add kimbo128/aisig` |
| Gemini CLI | `gemini skills install https://github.com/kimbo128/aisig.git --path skills/aisig` |
| Any other | Copy [`skills/aisig/`](skills/aisig/) into the agent's skills folder, e.g. `~/.claude/skills/aisig/` |

Then ask:

> *"Answer my question and sign the answer."*
> *"Verify this text."* (followed by the text and its `aisig` block)

The skill needs a shell, but no network and no dependencies beyond the operating system:
- Windows: PowerShell, with the key in the TPM.
- Linux and macOS: Bash and OpenSSL.

> [!NOTE]
> Use AISIG in an agent that runs **on your own computer**. In sandboxed web chats, the scripts would run on a server with a throwaway key, and the receipt would prove nothing about you.

### From the command line

```sh
# Windows (PowerShell 5.1+, key in the TPM)
powershell -NoProfile -ExecutionPolicy Bypass -File skills/aisig/aisig.ps1 sign   -File answer.md -Model claude-opus-5-5
powershell -NoProfile -ExecutionPolicy Bypass -File skills/aisig/aisig.ps1 verify -File signed.md

# Linux / macOS (Bash + OpenSSL, key in ~/.aisig)
bash skills/aisig/aisig.sh sign   answer.md claude-opus-5-5
bash skills/aisig/aisig.sh verify signed.md
```

### Verify in the browser

<p align="center">
  <a href="https://kimbo128.github.io/aisig/"><img src="docs/images/verifier.png" alt="The AISIG verifier page showing a VALID result" width="640"></a>
</p>

[kimbo128.github.io/aisig](https://kimbo128.github.io/aisig/) is a single static HTML file. Verification runs in your browser and nothing is sent anywhere. You can also download [`verify/index.html`](verify/index.html) and open it offline.

### Verify with nothing but OpenSSL

SPEC.md, [Annex B](SPEC.md#annex-b--reference-commands-informative) shows the commands. A receipt can be checked without any AISIG software at all.

## What a receipt proves, and what it does not

| ✅ Proves | ❌ Does not prove |
|---|---|
| The text is byte-for-byte what the key holder signed | That an AI wrote the text (`model` is declared) |
| No one without the private key can create or alter the receipt | That the declared time is true beyond the signing computer's clock |
| Which key signed it, shown as a fingerprint | That the content is correct |
| With `seq`/`prev`: whether receipts are missing from a chain | That an unsigned text was *not* produced by an AI |

**Who owns a key** is the verifier's decision. Compare the fingerprint with the one the signer gave you, or use certificates from your organization's PKI. There is no central registry.

## Design principles

- **Self-contained.** Everything needed to verify is in the receipt.
- **Offline and serverless.** Nothing to operate, nothing that can go down, nothing that can be switched off.
- **Boring cryptography.** SHA-256, ECDSA P-256 (ES256) or RSA. Available in every OS, browser and in OpenSSL.
- **Decentralized trust.** No CA, trust list or registry is built in.
- **Small.** A few text fields and five normalization rules. A complete verifier fits in about 120 lines of JavaScript.
- **A building block.** It can be carried inside C2PA manifests and fits ALCOA+ data-integrity requirements in regulated industries (SPEC.md, Annexes C and D).

## For regulated environments (GxP, ALCOA+)

Optional fields record the **signer**, **host**, **purpose** (e.g. `analysis`, `review`, `approval`), the **prompt hash** and the hashes of the **source documents** an answer relied on. A reviewer can **countersign** by appending a second receipt. AISIG is a component: compliance still depends on validation, clock control, key management and archiving in your quality system.

## Repository

| Path | Contents |
|---|---|
| [`SPEC.md`](SPEC.md) | Specification, version 1 (draft) |
| [`skills/aisig/`](skills/aisig/) | Agent skill and Claude Code plugin: `SKILL.md`, `aisig.ps1` (Windows, TPM), `aisig.sh` (OpenSSL) |
| [`.claude-plugin/`](.claude-plugin/) | Plugin marketplace manifest |
| [`verify/index.html`](verify/index.html) | Browser verifier, also served at [kimbo128.github.io/aisig](https://kimbo128.github.io/aisig/) |
| [`test-vectors/`](test-vectors/) | Conformance vectors with expected results |
| [`tests/run.sh`](tests/run.sh) | Runs all three verifiers against the vectors and cross-checks sign/verify between tools |

```sh
bash tests/run.sh
```

## Contributing

Issues, reviews of the specification and independent implementations, in any language, are very welcome. An implementation is conformant when it passes the [test vectors](test-vectors/). Changes to the format go into `SPEC.md` first.

## Status and license

Draft, version 1. "AISIG" is a working title.
Specification: [CC BY 4.0](LICENSE-SPEC). Code, skill, verifier and test vectors: [Apache License 2.0](LICENSE).
