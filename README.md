# FortiVM runtime

Prebuilt **GPL binary runtime packs** for [FortiVM](https://github.com/gohlerdev/FortiVM) —
the guest data the app downloads on first run: a custom **aarch64 Linux kernel** +
**initramfs**, a minimal **Alpine** rootfs squashfs, and **edk2/QEMU** firmware/data.

These are build artifacts of FortiVM's `build-all.sh` pipeline. Corresponding source
and build instructions are in the FortiVM repo and its upstreams — **QEMU** (GPLv2),
**Alpine Linux**, and the **Linux kernel** (GPLv2). Distributed under the GPL.

## Packs
| Tag | Asset | Contents |
|---|---|---|
| `runtime-v1` | `fortivm-runtime-v1.zip` | vmlinuz, initrd.img, alpine-rootfs.squashfs, qemu-data/ (edk2 + roms + keymaps) |
