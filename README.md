# ZWRT SG350H 云编译（lumen + UPnP + IPTV）

用 GitHub Actions 在线编译 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的 **星网锐捷 SG350H** 固件。
纯上游编译：每次 `git clone --depth=1` 取最新 master，不改任何源码，只写 `.config`。

## 机型信息

| 项 | 值 |
|---|---|
| Target | `zte / zx279133` |
| Profile | `DEVICE_star_sg350h` |
| SoC | ZX279133（双核 A53） |
| 架构 | `aarch64_cortex-a53` |
| 网口 | 10G PON 光口 + 2.5G + 3×1G + USB |

## 编入的插件

| 插件 | 作用 | 位置 |
|---|---|---|
| `luci-app-lumen` | 轻量纯 C 边缘网关：DNS / DDNS / ACME / TLS 反代 / 中继 / 端口转发 | 上游内置 `package/fxfall/` |
| `luci-app-upnp` + `miniupnpd-nftables` | UPnP IGD / NAT-PMP / PCP，nftables(fw4) 版 | feeds（luci / packages） |
| `luci-app-zte-iptv` + `zte-iptv-omcproxy` + `zte-iptv-msd` | IPTV 二层桥 / fw4 组播代理 / MSD 快转 | 上游内置 `package/zte/` |

## 用法

1. 在 GitHub 新建一个**公开或私有**仓库（不要 fork 别人的，fork 仓库的 Actions 常被停用）。
2. 把本目录（含 `.github/workflows/build-sg350h.yml`）推到该仓库 `main` 分支。
3. 仓库 → **Settings → Actions → General**，确认 `Workflow permissions` 选 **Read and write permissions**（用于发 Release）。
4. 仓库 → **Actions** → 左侧 `Build ZWRT SG350H (lumen + UPnP + IPTV)` → **Run workflow**。
   可填自定义 tag，留空自动生成 `zwrt-SG350H-lumen-upnp-iptv-<日期>-<sha>`。
5. 约 1–1.5 小时后，产物同时出现在 **Releases** 和该次运行的 **Artifacts**（保留 30 天）。

命令行推送（本机装好 `gh` 并已 `gh auth login`）：

```bash
cd sg350h-zwrt-build
gh repo create sg350h-zwrt-build --public --source=. --remote=origin --push
gh workflow run build-sg350h.yml --repo <你的账号>/sg350h-zwrt-build --ref main
```

## 产物

- `*squashfs-sysupgrade.bin` — 网页升级（保留配置刷写）
- `*initramfs.itb` — 内存引导，TTL / TFTP 救砖用
- `*.manifest`、`sha256sums`、`profiles.json`、`config.buildinfo`

## 关键设计

- **luci feed pin 修复**：上游 `feeds.conf.default` 里 pin 的 `fxfall/luci@<sha>` 已被远端 force-push 抹掉，直接 `feeds update` 会报 `not our ref`。workflow 里动态改写成 `fxfall/luci` 当前 master HEAD。
- **配置断言**：`make defconfig` 会静默丢掉不满足依赖的包，所以对 6 个关键包逐个校验，缺一个就 `exit 1`，并追加一次重跑。
- **manifest 校验**：编译完成后确认 6 个包真的进了镜像，否则判定失败（避免"编成功但没插件"）。
- **dl 缓存**：`actions/cache` 缓存 `dl/`，第二次起明显提速。
- 不启用 dae / mcfast，因此不需要宿主机 LLVM 与内核 BTF，编译更快、更省磁盘。

## 刷机红线

ZX279133 一系的 sysupgrade 是 tar + 480 字节 kernel-slot 容器，先写内核再写 rootfs，中途断电会留下"有电、网口亮、系统起不来"的状态。
刷前务必确认串口 / U-Boot 救援方式，并备份原厂分区；带 Wi-Fi 的 PON 机型上游仍标注"未实机验证"。
