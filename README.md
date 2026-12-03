# k30pro-hakios-build

CI 构建 Redmi K30 Pro (`lmi` / `lmipro`) 的 HakiOS 启动载荷。

## 已固定的事实

| 项 | 值 | 说明 |
|---|---|---|
| 设备树基线 | `JopangJovan/hackios-xnu-kernel-umi` @ `77fa050` (2026-10-29) | 唯一能让 `02-loader-lmi-full.patch` 干净应用的提交 |
| loader 补丁 | `patches/02-loader-lmi-full.patch` | 只改 `devices/xiaomi-mi-10/loader/loader.c`；`01-loader-screenshot-fix.patch` 已包含在其中 |
| 工具链 | `clang` + `lld-link`（Ubuntu 24.04 自带 18） | 交叉编译到 `aarch64-unknown-windows`，产出 PE32+ `loader.efi` |

## 产物

`build-loader` 工作流上传 `loader.efi`（UEFI 应用，`efi_application` 子系统，基址 `0xA1000000`）。

> 未注入 iOS 身份：`mkidentity.sh --placeholder`。要产出可用于 iOS 的 loader，需用 iOS 16.5 IPSW 的
> `DeviceTree.d22ap.im4p` 重新生成 `identity.h`（Apple 数据不进仓库）。
