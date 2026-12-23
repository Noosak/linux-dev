# Linux & Embedded Linux Development Plugin

Portable AI coding agent plugin covering Linux kernel, embedded Linux (OpenWrt, Buildroot, Yocto), POSIX manpages, and read-only host diagnostics.

## Bundled Components

- `skills/linux-dev`: Kernel/embedded Linux ABI checks, driver locking and `devm_*` unwind hygiene, userspace non-blocking I/O, and read-only diagnostics.

## Optional Local MCP Setup

Local `mcp_config.json` and `venvs/` (for `linux-mcp`) are intentionally gitignored. Bind `manpage` and `linux_diagnostics` endpoints locally without committing host-specific paths or credentials.

## Verification

```sh
python -B scripts/verify_plugin.py --install-hooks
python -B scripts/verify_plugin.py
```
