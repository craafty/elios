# Setting up a machine to work on eliOS

This lists every tool the build, the tests and the checks use, and where
each one comes from. The project was built on Ubuntu 26.04 (x86_64). Each
tool below has the version that was in use, which is known to work.

## Everything the build needs

| Tool | Used for | Version known to work | Ubuntu/Debian package |
|------|----------|-----------------------|-----------------------|
| rustup | Installs the pinned nightly from `rust-toolchain.toml` (rust-src, llvm-tools, rustfmt, clippy, the UEFI and bare-metal targets) on the first `cargo` run | nightly-2026-10-10 (rustc 1.101.0-nightly 32dba69d6) | [rustup.rs](https://rustup.rs) |
| QEMU | `cargo xtask run`, `test`, `session` | 10.2.1 | `qemu-system-x86` |
| OVMF | QEMU's UEFI firmware. xtask looks in the usual distribution paths, or uses `OVMF_PATH` | edk2 from Ubuntu 26.04 | `ovmf` |
| KVM | Fast virtualization. Without `/dev/kvm`, QEMU emulates the CPU (as `--no-kvm` does), which is much slower | Linux kernel | (built in; add yourself to the `kvm` group) |
| C compiler | Builds `user/c/*.c` into **static x86_64 Linux** executables. **`cargo xtask test` needs them**: the process tests run `ctest`, `threadtest`, `permtest` and the others | gcc 15.2 | `gcc` (plus `libc6-dev`, which gcc pulls in) |
| `ldd` | Copies the host's glibc and dynamic linker for `hello-dynamic` | glibc's | `libc-bin` |
| BusyBox (static) | Optional. Copied in from `/usr/bin/busybox` and gives vi, awk, sed, find, etc. Skipped if missing | 1.37.0 | `busybox-static` |
| git, gh | Pushing to github.com/craafty/elios | | `git`, `gh` |

One line for Ubuntu/Debian:

```sh
sudo apt install qemu-system-x86 ovmf gcc busybox-static git gh \
    e2fsprogs dosfstools openssl python3 ffmpeg
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

## Extra tools for the host unit tests

`cargo test -p fat -p ext2 -p apk -p tls -p truetype -p sbc` compares the
code against reference tools. A test whose tool is missing either skips
or fails:

| Tool | Test | Package |
|------|------|---------|
| `e2fsck`, `mke2fs`, `debugfs` | ext2 (volumes are checked by e2fsck; Linux-made volumes are read) | `e2fsprogs` |
| `fsck.vfat` | fat | `dosfstools` |
| `python3` (its `zlib`) | apk's inflate against zlib | `python3` |
| `openssl` | tls handshakes against `openssl s_server` | `openssl` |
| `ffmpeg` | sbc: ffmpeg must decode our SBC frames | `ffmpeg` |
| FreeRADIUS (optional) | tls PEAP sign-in, only with `RADIUS_SERVER=127.0.0.1:1812`. The server needs secret `testing123` and a user `testuser`/`testpass` | `freeradius` |

Looking at what the laptop sends back:

- `ffmpeg -f sbc -i target/headset.sbc out.wav` plays what the pretend
  Bluetooth headset got.
- `addr2line` (from `binutils`) symbolizes crash addresses.

## Things xtask makes that don't need saving

Everything in `target/` can be rebuilt: the disk images, `alpine-cache`
(Alpine packages, downloaded again on demand), `ovmf-vars*.fd` (QEMU's
firmware settings; `--fresh` resets them) and the pretend devices'
outputs.

## Working on a Mac

The project assumes the build machine is **x86_64 Linux**, in four places:

1. **The C test programs** must be static x86_64 Linux ELF files. macOS's
   `cc` (clang) makes Mach-O files, so they don't build, and
   `cargo xtask test` fails its process tests.
2. **KVM** exists only on Linux. On a Mac, QEMU uses `hvf` on Intel Macs
   (xtask doesn't turn it on yet) or slow full emulation on Apple Silicon,
   which has to emulate an x86_64 CPU.
3. **OVMF**: Homebrew's QEMU ships it as
   `$(brew --prefix)/share/qemu/edk2-x86_64-code.fd`, which isn't in
   xtask's search list. Point `OVMF_PATH` at it.
4. **BusyBox, `ldd`, glibc** come from the host system: none of them exist
   on macOS.

The Rust parts (the kernel, eliboot, userland, xtask, the shared crates)
build on macOS. rustup installs the same pinned nightly and the targets
are all cross-compiled anyway.

**Recommended: do the work inside an x86_64 or arm64 Linux VM on the Mac**
([OrbStack](https://orbstack.dev) or [UTM](https://mac.getutm.app),
running Ubuntu), and follow the Ubuntu steps above inside it.

- On an **Intel Mac**, an x86_64 VM gets nested KVM in some hypervisors
  (VMware Fusion, Parallels). Otherwise QEMU inside it emulates.
- On an **Apple Silicon Mac**, the Linux VM is arm64 and two things change:
  - QEMU always emulates the x86_64 CPU. Use `--no-kvm`, and expect boots
    and tests to take several times longer.
  - The C programs need an x86_64 cross compiler: `sudo apt install
    gcc-x86-64-linux-gnu`, then build with `CC=x86_64-linux-gnu-gcc`.
    `hello-dynamic` also needs the x86_64 glibc (`libc6-amd64-cross`)
    and an `ldd` that understands it, so it may need a small xtask change.

To work natively on macOS without a VM instead, you'd need: Homebrew
`qemu`, `OVMF_PATH` as above, a musl cross compiler for the C programs
(`brew install filosottile/musl-cross/musl-cross`, then
`CC=x86_64-linux-musl-gcc`), and `e2fsprogs` and `dosfstools` from
Homebrew (their programs are keg-only, so add them to `PATH`). The
dynamic-linking test, BusyBox and KVM speed are lost. This hasn't been
tried yet.

## Flashing the USB stick for the T440p

`cargo xtask image --release` writes `target/eliOS.img`. On Linux:
`sudo dd if=target/eliOS.img of=/dev/sdX bs=4M conv=fsync`. On macOS: find
the stick with `diskutil list`, `diskutil unmountDisk /dev/diskN`, then
`sudo dd if=target/eliOS.img of=/dev/rdiskN bs=4m`. The laptop writes its
log to `logs/boot.log` on the stick's FAT partition, which macOS can read.
