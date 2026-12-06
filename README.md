# ZWRT SG350H 云编译

STAR SG350H（`star_sg350h`，ZTE ZX279133）的自动云编译仓库。每次构建都从上游**现拉最新源码**，只保留一份固定的设备配置，不做源码镜像。

## 为什么有这个仓库

原来用的 fork `estasweetz189-pixel/ZWRT` 被 GitHub 关闭了 Actions（所有 workflow dispatch 一律 422 `Actions has been disabled for this repository`，而权限接口仍显示 `enabled:true`）。fork 里改权限无效，所以单独建了这个**非 fork** 仓库，只放一份 workflow；源码在构建时 clone，配置即代码。

## 构建内容

- 源码：`https://github.com/fxfall/ZWRT.git`，分支 `master`，每次构建 `git clone --depth=1` 取最新提交
- 设备：`CONFIG_TARGET_zte_zx279133_DEVICE_star_sg350h=y`
- 保留插件：`luci-app-prism`
- 排除：`flowproxy` / `fwupdate` / `aerowrt` 主题 / `dae` / `mcfast` / `lxc` / `zt-iptv` 全套
- 配置在 `.github/workflows/build-sg350h.yml` 的 Configure 步骤里，改配置就是改这个文件

配置步骤自带断言：目标设备必须在、prism 必须为 `=y`、被排除的包出现即 `exit 1`，避免 `make defconfig` 静默丢包。

## 触发方式

- 手动：Actions → Build ZWRT (SG350H) → Run workflow
- 自动：NAS 上每日 09:20 检查上游 HEAD，距上次成功构建满 7 天且上游有新提交才触发（无变化跳过，不浪费时长）
- 也可以用 `gh workflow run build-sg350h.yml --repo estasweetz189-pixel/zwrt-sg350h-build --ref main`

构建约 1.5 小时。

## 产物

Release tag 为 `SG350H-<run_number>`，资产：

- `immortalwrt-zte-zx279133-star_sg350h-squashfs-sysupgrade.bin` — 刷机用（已运行 OpenWrt 的设备在 LuCI 里升级）
- `immortalwrt-zte-zx279133-star_sg350h-initramfs.itb` — 救援/临时启动
- `*.manifest` / `sha256sums` / `config.sg350h.txt` / `config.buildinfo`

Release 说明里会写明本次对应的上游提交号。

## 刷机风险

ZTE ZX279133 一系 sysupgrade 是 tar + 480 字节 kernel-slot 容器，先写内核再写 rootfs，中途断电会留下「有电、网口亮、系统起不来」。刷前确认串口/U-Boot 救援方式，并备份原厂分区。
