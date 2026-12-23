---
name: linux-dev
description: "Engineering workflow and MCP lookup guide for Linux kernel, embedded Linux (OpenWrt, Buildroot, Yocto), drivers, syscalls, and remote Linux diagnostics. Use when writing Linux kernel/userspace C/Rust code, debugging embedded Linux targets, or inspecting system/driver behavior."
---

# Linux & Embedded Linux Development Guide

## Use the right reference source first

Before relying on memory for syscall flags, kernel APIs across versions, or sysctl/proc behavior, ground yourself using the connected MCP servers:

1. **Exact syscalls, libc, and config formats (`manpage` MCP)**: Look up `man(2)` syscalls, `man(3)` library functions, `man(5)` file formats, `man(7)` kernel/socket/signal/epoll/netlink semantics, and `man(8)` system utilities.
2. **Upstream kernel & embedded distro source (`deepwiki` MCP)**:
   - Linux kernel: `torvalds/linux`
   - Bootloader: `u-boot/u-boot`
   - Embedded distros: `openwrt/openwrt`, `buildroot/buildroot`
3. **Read-only remote host diagnostics (`linux_diagnostics` MCP)**: Use for safe, non-mutating inspection of remote Linux machines (system info, logs/journal, services, storage, network, performance metrics) before making changes.

## Workflow guardrails

### 1. Target version & ABI first
- Always confirm the target's exact kernel version (`uname -r`), architecture (`uname -m`), libc (`ldd --version`: glibc vs musl), and kernel config (`/proc/config.gz` or `/boot/config-*`) before selecting kernel APIs or cross-compiled binaries.
- On OpenWrt / Buildroot / Alpine targets (musl libc), verify binary linking (`ldd` / `readelf -d`) or build statically so glibc-only symbols do not break at runtime.

### 2. Kernel & driver engineering hygiene
- **Context & locking**: Never sleep or allocate with `GFP_KERNEL` while holding a spinlock, in atomic/softirq/hardirq context, or inside RCU read-side critical sections (use `GFP_ATOMIC` or defer to a workqueue/threaded IRQ).
- **Resource lifetime**: Prefer `devm_*` managed APIs in probe paths and audit error-unwind ordering (`goto err_*` labels) on every failure return.
- **Return codes**: Return standard negative errno values (`-EINVAL`, `-ENOMEM`, `-EBUSY`, `-EPROBE_DEFER`) and check `IS_ERR()` / `PTR_ERR()` consistently.
- **Devicetree & validation**: Validate bindings and DTS changes with `dtbs_check` and kernel style with `scripts/checkpatch.pl` when working in a kernel tree.

### 3. Userspace systems & networking
- Handle `EINTR`, partial reads/writes, `EAGAIN`/`EWOULDBLOCK` on non-blocking sockets/FDs, and `SO_CLOEXEC` / `O_CLOEXEC` explicitly.
- When diagnosing performance or hangs on Linux, separate CPU, I/O, lock contention, and syscall overhead (`perf`, `strace -c`, `ss -tlnp`, `dmesg -T`, `/proc/<pid>/status`).

### 4. Embedded Linux deployment hygiene
- Never assume large rootfs/overlay space on routers or SBCs; verify `df -h`, persistent mount UUIDs (`/etc/fstab` or `/etc/config/fstab`), and service supervisor startup ordering (`systemd` `After=` or OpenWrt `procd` mount wait).

## Boundary & Stop Conditions

- **Out of boundary**: Userspace/generic kernel advice cannot substitute for target-specific `uname -r`, libc ABI (`glibc` vs. `musl`), kernel config, or rootfs limits.
- **Forbidden wrong defaults**: Never assume `glibc`-only symbols on OpenWrt/Buildroot `musl`, sleep/`GFP_KERNEL` inside spinlocks/RCU/IRQ context, or ignore partial reads/writes/`EINTR`/`EAGAIN`.
- **Fail-closed stop**: Emit `[BLOCKED_SPEC_UNANCHORED]` if kernel version, arch, libc, or `/proc/config.gz` is unknown before writing drivers/ABI code, and `[OUT_OF_BOUNDARY]` for non-Linux targets.
