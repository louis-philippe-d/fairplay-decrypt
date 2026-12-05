# IPA decryptor

Decrypt FairPlay-encrypted iOS apps (IPAs) using the 16-byte credential
of the Apple account that owns each IPA. Decryption runs on macOS and
Linux with Python and a C compiler. Getting the credential requires a
jailbroken iOS device; [credential retrieval](credential-retrieval/README.md)
covers that step and writes `credential.bin`.

Supports version-3 and version-5 SUPF, 448-byte and 440-byte SINF `priv`
records (a 440-byte record must end in eight zero bytes), and encrypted
arm64 Mach-O slices. The output IPA keeps the same ZIP layout with
encrypted pages decrypted and `cryptid` cleared.

## Status

Audited 2026-12-04. Small, focused tool. Last commit 2026-10-23
(RootHide support for credential retrieval). No tests, no CI, and no
LICENSE file in the repository.

## Requirements

- Python 3.9+ (exercised here on 3.14)
- A C compiler (`cc` — Clang or GCC)
- Python package `cryptography` (>= 41, per `requirements.txt`)
- Credential retrieval only: macOS with Xcode and `ldid`, one paired
  jailbroken iOS 10+ device over USB, and `idevice_id`, `iproxy`, `ssh`
  on the host (details in `credential-retrieval/README.md`)

## Run

From this directory, on Linux or macOS:

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
make
```

`make` builds `transform`, the small C helper that `decrypt.py` runs as
a subprocess (it needs `transform_const_data.bin` from this directory).
On macOS, `make` also builds the credential-retrieval bundle, which
requires Xcode and `ldid`; on Linux it builds only `transform`.

No Docker. The repository has no Dockerfile or compose files.

## Usage

### Decrypt an IPA

```sh
python decrypt.py /path/to/encrypted.ipa /path/to/decrypted.ipa \
  --credential /path/to/credential.bin
```

- `ipa` — an encrypted IPA the credential's account is authorized for.
- `output` — where to write the decrypted IPA. It must not exist; the
  tool refuses to overwrite.
- `--credential` (optional) — a 16-byte credential file. Default:
  `credential.bin` in the directory containing `decrypt.py` (not the
  current working directory).

The tool prints one line per decrypted binary, e.g.
`01/02 pages=<n> Payload/App.app/App`, then a summary line:
`decrypted-binaries=<n> pages=<n> output=<path>`.

### Retrieve the credential

Needs macOS (Xcode + `ldid`) and one paired jailbroken device with root
SSH key access and at least one App Store app installed. RootHide
jailbreaks are supported (the retriever resolves the real `/var/tmp`
via `jbroot`). Build the bundle, then from the project root:

```sh
python3 credential-retrieval/retrieve.py --output-dir /path/to/new-dir
```

The output directory must not exist; it receives `credential.bin` for
`decrypt.py --credential`. Options: `--ipa` or `--sinf` to select an
account's license, `--sinf-member` for IPAs with distinct license
selectors, `--ssh-port` (default 2222), `--device-udid`, and `--bundle`
to point at a prebuilt bundle. Full walkthrough:
`credential-retrieval/README.md`.

## Configuration

None. There are no config files or environment variables; everything is
a command-line argument. `transform_const_data.bin` is fixed build data
for the transform helper, not something to edit.

## Project layout

- `decrypt.py` — CLI: reads an encrypted IPA, writes a decrypted IPA
- `core.py` — SINF/SUPF parsing, key derivation, AES page decryption
- `transform.c`, `transform`, `transform_const_data.bin` — table-backed
  16-byte block-transform helper, built by `make`
- `credential-retrieval/` — device-side retriever (C programs,
  entitlements, `retrieve.py`, `native_ssh.py`); see its `README.md`
- `Makefile`, `requirements.txt` — build and Python dependencies

## CI and hooks

None. There are no GitHub Actions workflows, no hooks, and no test
suite.

## License

No LICENSE file exists in the repository, so no license is granted or
implied by the repository contents.
