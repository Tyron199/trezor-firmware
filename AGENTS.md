# AGENTS.md

## Cursor Cloud specific instructions

### Product overview

This repository is the **Trezor Firmware** monorepo (Core + Legacy + Python client + shared crypto/storage). Primary interactive development flow is **Trezor Core on the unix emulator**, driven by **Poetry** and **trezorctl** / pytest.

### Toolchain

- **Nix** (`shell.nix` at repo root) provides compilers, Rust, SDL, ARM GCC, Poetry, etc. CI uses the same pattern as `.github/actions/environment/action.yml`.
- **Poetry** manages the Python venv (`.venv`) and must wrap Python-facing commands: `poetry run …` or `poetry shell`.
- **Git submodules** under `vendor/` are required before building; refresh with `git submodule update --init --recursive`.

### Nix daemon

Cloud VMs need the Nix daemon running before `nix-shell` works. If `nix` is on `PATH` but builds fail with “cannot connect to socket”, start it:

```bash
export PATH="/nix/var/nix/profiles/default/bin:$PATH"
sudo /nix/var/nix/profiles/default/bin/nix-daemon &
```

(PATH export is also appended to `~/.bashrc` in the setup snapshot.)

### Common commands (run from repo root)

| Task | Command |
|------|---------|
| Enter dev shell + sync Python deps | `nix-shell --run "poetry install --sync"` |
| Quick Python style (isort/black) | `nix-shell --run "poetry run make pystyle_quick_check"` |
| Build Core emulator | `nix-shell --run "poetry run make -C core build_unix_frozen"` |
| Emulator startup sanity | `nix-shell --run "poetry run make -C core test_emu_sanity"` |
| Run shared crypto tests | `nix-shell --run "./crypto/tests/test_check"` |
| Start emulator (keep running) | `cd core && nix-shell --run "poetry run ./emu.py --headless --disable-animation --temporary-profile"` |
| Talk to emulator | `nix-shell --run "poetry run trezorctl list"` |

**Important:** Use `poetry run make -C core …`, not bare `make -C core …`, so `python` and tools like `layout_parser` resolve from the Poetry venv.

### Emulator gotchas

- Default UDP port is **21324** (`TREZOR_PATH=udp:127.0.0.1:21324`).
- `--slip0014` / `--mnemonic` initialization uses **debuglink**; in `--headless` mode debuglink may be unavailable and `emu.py` can crash during wipe. Prefer `--temporary-profile` without `--slip0014` for a long-running headless emulator, or use the sanity target above for a short-lived check.
- Full device test suites (`make -C core test_emu`, etc.) spawn the emulator automatically; see `core/Makefile` and `.github/workflows/core.yml`.
- Some Core **unit** tests need the **model_server** from `vendor/ts-tvl` (see `.github/workflows/core.yml`); not required for emulator build/sanity/trezorctl smoke tests.

### Services (typical Core dev)

| Service | Required for | Notes |
|---------|----------------|-------|
| Nix dev shell | Builds, tests, lint | `nix-shell` |
| Poetry venv | Python tools, trezorctl, pytest | `poetry install` |
| Core emulator | E2E / manual trezorctl | `core/emu.py` or pytest with `--control-emulators` |
| trezord-go (bridge) | Suite / bridge protocol | External; optional for UDP emulator + trezorctl |
| model_server | Some `make -C core test` unit tests | Optional for emulator smoke |

### Legacy / Nordic

- **Legacy (Trezor One):** `legacy/script/setup` then `poetry run ./script/cibuild` under `legacy/` — separate from Core emulator workflow.
- **Nordic BLE (`nordic/`):** nRF Connect SDK / west; only needed for T3W1 BLE gateway work.

See `README.md` and https://docs.trezor.io for full documentation.
