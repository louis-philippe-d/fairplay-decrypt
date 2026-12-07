# AGENTS.md — fairplay-decrypt

Small FairPlay IPA decryptor: a Python 3.9+ CLI (`decrypt.py`), a C
helper (`transform`), and a device-side credential retriever
(`credential-retrieval/`). Runs on macOS and Linux; retrieval needs a
jailbroken iOS 10+ device.

## Commands

- Build helper: `make` (Linux: builds `transform`; macOS: also builds
  the credential bundle — needs Xcode and `ldid`)
- Python deps: `python -m pip install -r requirements.txt`
  (cryptography >= 41)
- Decrypt: `python decrypt.py in.ipa out.ipa --credential cred.bin`
- Retrieve: `python3 credential-retrieval/retrieve.py --output-dir DIR`
- CLI reference: `python decrypt.py --help` and
  `python3 credential-retrieval/retrieve.py --help`

## Tests

None. No test suite, no CI. Verify changes by running the CLIs, the
`transform --batch` protocol, and — when material is available — a real
encrypted-IPA round-trip.

## Layout

- `decrypt.py` — CLI entry point
- `core.py` — SINF/SUPF parsing, key derivation, AES page decryption
- `transform.c` + `transform_const_data.bin` — block-transform helper
  (table-driven, generated data; do not hand-edit)
- `credential-retrieval/` — iOS-side C programs, `retrieve.py`,
  `native_ssh.py` (USB SSH + iproxy + jbroot/RootHide handling)

## Rules

- Never commit IPAs, credentials, SINFs, UDIDs, pairing records, keys
  or logs — they are gitignored; keep it that way
- `decrypt.py` must never overwrite an existing output; preserve that
- Device-side C builds with `-Werror`; keep warnings clean
- Python files use `from __future__ import annotations` — keep
  3.9-compatible (no 3.10-only syntax at runtime)
- Exact wire invariants matter: SINF priv length 440/448 (440 ends in
  8 zero bytes), SUPF version 3 or 5, one arm64 slice, `cryptid`
  cleared after decryption
