# Kernel prebuilts for the Xiaomi Pad 8 Pro (piano)

| | |
| --- | --- |
| Path | `device/xiaomi/piano-kernel` |
| Source | [alxp kernel](https://github.com/xiaomi-pad-8-pro-development/android_kernel_xiaomi_piano) |
| Built by | [auto](https://github.com/xiaomi-pad-8-pro-development/auto) |

| Branch | Kernel |
| --- | --- |
| `6.6` | Plain |
| `6.6-sukisu` | SukiSU Nova + SUSFS + NoMount |

Build the rooted variant with `SUKISU=1` in the auto repository. Its `SukiSU-Nova.apk` is a separate installer.

Every module is built from source. One commit per branch, replaced on each release.
