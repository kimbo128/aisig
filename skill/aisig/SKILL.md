---
name: aisig
description: Signs an AI answer with an AISIG receipt (a block at the end of the answer that proves this user, on this computer, produced exactly this text with this AI at this time) and verifies AISIG receipts. Use when the user asks to sign, seal or "belegen" an answer, or to check/verify a text that ends with an ```aisig block. Works offline.
---

# AISIG: sign and verify AI answers

AISIG adds a small receipt block at the end of an answer. Anyone can later check, offline, that the text is unchanged
and was signed with this user's key on this computer at the stated time. Specification: `SPEC.md` in the AISIG repository.

## Data flow (what this skill does on the computer)

- **No network access.** Nothing is sent anywhere.
- **Reads** only the answer text you write to a temporary file, and optionally a prompt file.
- **Writes** nothing except that temporary file, which is deleted afterwards. On first use it creates one signing key:
  - Windows: in the TPM, or in the Windows key store if there is no TPM. The key is non-exportable and bound to this user account.
  - Linux and macOS: the file `~/.aisig/key.pem`, readable only by the user.
- The tools are the two scripts next to this file: `aisig.ps1` (Windows) and `aisig.sh` (Linux, macOS, Git Bash). Both are short and readable.
- On Windows, `-ExecutionPolicy Bypass` applies only to that single PowerShell process.

In the commands below, `<dir>` is the directory containing this SKILL.md.

## When to use

- **Sign** only when the user asks for it, e.g. "sign this", "signiere das", "belege die Antwort", "with AISIG receipt".
  Do not sign answers on your own initiative.
- **Verify** when the user asks to check a text that ends with an `` ```aisig `` block, or gives a file to check.

## Sign

1. Write the final answer. If the user asks to sign an earlier answer, use that answer **exactly as it was**.
2. Write exactly that text, unchanged, to a temporary file, e.g. `aisig-answer.md` in the system temp directory (UTF-8).
3. Run the tool. `<model>` is the exact model identifier you are running as, taken from your system context. Never guess a different one; use `unknown` if you do not know it. A purpose is optional, e.g. `draft`, `analysis`, `review`.
   - Windows:
     `powershell -NoProfile -ExecutionPolicy Bypass -File "<dir>/aisig.ps1" sign -File "<tmp-file>" -Model "<model>" [-Purpose "<purpose>"]`
   - Linux, macOS, Git Bash:
     `bash "<dir>/aisig.sh" sign "<tmp-file>" "<model>" ["<purpose>"]`
4. Reply with:
   - the answer text, character for character identical to the file;
   - one empty line;
   - the complete `` ```aisig `` block printed by the tool, unchanged.

   Write nothing after the block.
5. Delete the temporary file.

On the first signature, tell the user once that a signing key was created. Show its fingerprint (`aisig.ps1 info` or `aisig.sh info`), so they can give it to people who should recognize their receipts.

## Verify

1. If the user gives a file path, use that file. Otherwise write the text the user provided, **exactly** including the receipt block, to a temporary file.
2. Run:
   - Windows: `powershell -NoProfile -ExecutionPolicy Bypass -File "<dir>/aisig.ps1" verify -File "<file>"`
   - Linux, macOS, Git Bash: `bash "<dir>/aisig.sh" verify "<file>"`
3. Report the tool's result lines **unchanged**, then explain them in the user's language:
   - **VALID**: the text is unchanged and was signed with the key shown.
   - **ALTERED**: the receipt is genuine, but the text was changed or not copied exactly. Suggest copying the raw text with the chat's copy button.
   - **INVALID**: the receipt was forged or modified.
   - **MALFORMED**: the receipt is damaged, incomplete or uses an unsupported key. The Windows tool checks P-256 keys only; for RSA keys or certificates, use `aisig.sh` or the verifier page.
4. Delete the temporary file if you created one.
5. Mention that anyone can check independently, without AI: with `verify/index.html` from the AISIG repository in any browser, or with the OpenSSL commands in SPEC.md Annex B.

## Rules

- Never compute hashes or signatures yourself, and never decide a result yourself. Only the tool's output counts. If the tool cannot run, say so; do not guess.
- Never change a single character of a signed answer, including its formatting, after signing.
- Never read, print or copy the private key.
- Time, user, computer and model in a receipt are declared by this computer. A receipt proves that the text is unchanged and was signed with this key. It does not prove that the content is true.
