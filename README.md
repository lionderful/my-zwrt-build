> **项目说明**：`fxfall/ZWRT` 仅提供源码与平台/驱动/微码适配的代码更新，**不提供官方预编译固件，也不长期托管 `kmod` 软件源**。
>
> 由于上游 ImmortalWrt 官方软件源不包含 `zte/zx279133` 与 Linux 7.3.8 内核构建，且 `kmod` 内核模块与当次编译的内核 `vermagic` 强绑定，强烈建议大家利用 **GitHub Actions** 建立自己的自动化编译仓库，随时同步最新代码、自由增减插件并发布到自己的 **GitHub Releases**。

---

## 目录

1. [新建自己的 GitHub 仓库](#1-新建自己的-github-仓库)
2. [编写配置文件 `configs/my.config`](#2-编写配置文件-configsmyconfig)
3. [添加工作流 `.github/workflows/build-zwrt.yml`（已集成 `ccache` 加速）](#3-添加工作流-githubworkflowsbuild-zwrtyml已集成-ccache-加速)
4. [关于 `ccache` 编译加速的说明与避坑点](#4-关于-ccache-编译加速的说明与避坑点)
5. [如何添加插件（内置插件 & 第三方插件）](#5-如何添加插件内置插件--第三方插件)
6. [触发编译、下载固件与在线升级](#6-触发编译下载固件与在线升级)
7. [进阶：保留 Lite 精简固件 + 自建专属 `kmod` 软件源](#7-进阶保留-lite-精简固件--自建专属-kmod-软件源)

---

## 1. 新建自己的 GitHub 仓库

不建议直接 Fork 整个源码库（后续同步上游容易出现合并冲突）。最省心的做法是**新建一个轻量的空仓库**（公开或私有均可，例如 `my-zwrt-build`），仓库里只需放两个文件：

```text
my-zwrt-build/
├── configs/
│   └── my.config                  # 你的机型与插件配置
└── .github/
    └── workflows/
        └── build-zwrt.yml         # 自动编译（含 ccache 加速）并发布到 Releases 的工作流
```

---

## 2. 编写配置文件 `configs/my.config`

在仓库中新建 `configs/my.config`，前 3 行指定平台与机型，开启 `ccache`，后面按需开启你需要的软件包和 `kmod-*`（构建时 `make defconfig` 会自动补齐全部依赖）：

```ini
# ==========================================
# 1. 目标平台与机型（必选，3 行）
# ==========================================
CONFIG_TARGET_zte=y
CONFIG_TARGET_zte_zx279133=y
# 将下方 DEVICE_ 后的机型 ID 替换为你自己的设备（完整列表见下方折叠区）
CONFIG_TARGET_zte_zx279133_DEVICE_zte_g7615av5=y

# ==========================================
# 2. 开启 ccache 编译缓存加速（强烈推荐）
# 注意：CONFIG_CCACHE 依赖 CONFIG_DEVEL，两行必须同时写，否则 make defconfig 会自动清除！
# ==========================================
CONFIG_DEVEL=y
CONFIG_CCACHE=y

# ==========================================
# 3. ZWRT 内置特色插件（按需取消注释）
# ==========================================
# NPU 硬件流控（中兴平台做 SQM 优先推荐此项，走硬件加速不占 CPU）
CONFIG_PACKAGE_luci-app-zte-sqm=y
# GitHub Releases 固件在线检测与升级
CONFIG_PACKAGE_luci-app-fwupdate=y
# ZTE 专用 IPTV（二层桥接 / 组播代理 / MSD 转单播）
# CONFIG_PACKAGE_luci-app-zte-iptv=y
# Prism 轻量级透明代理与 NPU TUN 直通控制器
# CONFIG_PACKAGE_luci-app-prism=y
# FlowProxy 流量分流界面
# CONFIG_PACKAGE_luci-app-flowproxy=y
# eBPF 透明代理 / 组播加速
# CONFIG_PACKAGE_dae=y
# CONFIG_PACKAGE_mcfast=y
# LXC 容器管理 / AeroWRT 主题
# CONFIG_PACKAGE_luci-app-lxc=y
# CONFIG_PACKAGE_luci-theme-aerowrt=y

# ==========================================
# 4. 常见官方 Feeds 软件与 kmod（按需取消注释）
# ==========================================
# 多拨与负载均衡 mwan3（自动拉起所需 iptables/kmod 依赖）
# CONFIG_PACKAGE_luci-app-mwan3=y
# CONFIG_PACKAGE_mwan3=y

# SMB 文件共享 / 挂载 CIFS / NTFS-3G / 内存压缩 ZRAM
# CONFIG_PACKAGE_luci-app-ksmbd=y
# CONFIG_PACKAGE_luci-app-cifs-mount=y
# CONFIG_PACKAGE_ntfs-3g=y
# CONFIG_PACKAGE_zram-swap=y

# Docker
# CONFIG_PACKAGE_luci-app-dockerman=y
# CONFIG_PACKAGE_dockerd=y

# USB 网卡（RTL8153 / 手机 USB 共享网络 / 4G-5G 拨号）
# CONFIG_PACKAGE_kmod-usb-net-rtl8152=y
# CONFIG_PACKAGE_kmod-usb-net-rndis=y
# CONFIG_PACKAGE_kmod-usb-net-cdc-ncm=y
# CONFIG_PACKAGE_uqmi=y
# CONFIG_PACKAGE_umbim=y

# nftables TProxy 透明代理依赖
# CONFIG_PACKAGE_kmod-nft-tproxy=y
# CONFIG_PACKAGE_kmod-nft-socket=y

# （可选）同时生成 initramfs.itb 救砖/过渡镜像
# CONFIG_TARGET_ROOTFS_INITRAMFS=y
```

<details>
<summary>点击展开：当前全部 17 个已支持机型 ID（替换第 3 行 <code>DEVICE_</code> 后的名称）</summary>

| 设备 | `DEVICE_` 后缀 ID |
| --- | --- |
| ZTE ZXSLC SR1010 | `zte_zxslc-sr1010` |
| ZTE ZXSLC SR1010 Max | `zte_zxslc-sr1010-max` |
| STAR SG350H | `star_sg350h` |
| CMDC HX5-9saLite | `cmdc_hx5-9salite` |
| ZTE F7005MV3 | `zte_f7005mv3` |
| ZTE F7005TV3 | `zte_f7005tv3` |
| ZTE F7015TV3 | `zte_f7015tv3` |
| ZTE F7015UV3b | `zte_f7015uv3b` |
| ZTE F7615MV3 | `zte_f7615mv3` |
| ZTE F7615MV30 | `zte_f7615mv30` |
| ZTE F7615UV3b | `zte_f7615uv3b` |
| ZTE G7615 (ZX279132) | `zte_g7615` |
| ZTE G7615AV5 | `zte_g7615av5` |
| ZTE G7615V2 | `zte_g7615v2` |
| ZTE G7715V5 | `zte_g7715v5` |
| Skyworth SK-D840N | `skyworth_sk-d840n` |
| Skyworth SK-D849N CU | `skyworth_sk-d849n-cu` |

</details>

---

## 3. 添加工作流 `.github/workflows/build-zwrt.yml`（已集成 `ccache` 加速）

在仓库中新建 `.github/workflows/build-zwrt.yml`（默认启用 `ccache` + `dl` 源码包双缓存，二次编译大幅提速）：

```yaml
name: Build ZWRT Firmware

on:
  workflow_dispatch:
    inputs:
      config_file:
        description: "配置文件路径"
        required: true
        default: "configs/my.config"
      enable_ccache:
        description: "启用 ccache + dl 缓存加速（首次建缓存，后续编译大幅提速）"
        type: boolean
        default: true
      all_kmods:
        description: "同时编译全部 kmod 模块并打包（适合自建 kmod 源）"
        type: boolean
        default: false
  # 如需每周自动同步 fxfall/ZWRT 最新代码并发布，取消下面两行注释：
  # schedule:
  #   - cron: "0 20 * * 0"

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-24.04
    timeout-minutes: 240
    env:
      # 按编译器内容哈希校验（避免 CI 每次重建 toolchain 时间戳变化导致 ccache 失效）
      CCACHE_COMPILERCHECK: content
      CCACHE_SLOPPINESS: file_macro,locale,time_macros
      # 限制 ccache 容量上限，避免超出 GitHub 仓库免费 10 GB 缓存总额
      CCACHE_MAXSIZE: 4G

    steps:
      - name: Checkout config repo
        uses: actions/checkout@v4

      - name: Free disk space
        run: |
          sudo rm -rf /usr/share/dotnet /opt/ghc /usr/local/lib/android /usr/local/share/boost
          df -h

      - name: Install build dependencies
        run: |
          sudo apt-get update -y
          sudo apt-get install -y \
            ack antlr3 asciidoc autoconf automake autopoint binutils bison build-essential \
            bzip2 ccache clang cmake cpio curl device-tree-compiler file flex gawk gettext \
            gcc-multilib g++-multilib git gperf haveged help2man intltool \
            lib32gcc-s1 libc6-dev-i386 libelf-dev libglib2.0-dev libgmp3-dev libltdl-dev \
            libmpc-dev libmpfr-dev libncurses-dev libpython3-dev libreadline-dev \
            libssl-dev libtool libyaml-dev lld llvm ninja-build p7zip p7zip-full patch \
            pkgconf python3 python3-pip python3-ply python3-docutils python3-pyelftools \
            qemu-utils re2c rsync scons squashfs-tools subversion swig texinfo time \
            uglifyjs upx-ucl unzip wget xmlto xsltproc xxd zlib1g-dev zstd

      - name: Clone fxfall/ZWRT (next)
        id: zwrt
        run: |
          git clone --depth=1 -b next https://github.com/fxfall/ZWRT.git zwrt
          SHA=$(git -C zwrt rev-parse --short HEAD)
          DATE=$(TZ='Asia/Shanghai' date +'%Y%m%d')
          echo "sha=${SHA}" >> "$GITHUB_OUTPUT"
          echo "tag=zwrt-${DATE}-${SHA}" >> "$GITHUB_OUTPUT"

      # 必须在 git clone 之后恢复缓存，否则非空 zwrt/ 目录会导致 git clone 失败
      - name: Restore ccache & dl cache
        if: ${{ github.event_name != 'workflow_dispatch' || inputs.enable_ccache }}
        uses: actions/cache@v4
        with:
          path: |
            zwrt/.ccache
            zwrt/dl
          key: zwrt-ccache-${{ hashFiles('configs/**') }}-${{ github.run_id }}
          restore-keys: |
            zwrt-ccache-${{ hashFiles('configs/**') }}-
            zwrt-ccache-

      - name: Add custom feeds / plugins (optional)
        working-directory: zwrt
        run: |
          # 【方式 A】追加第三方插件源到 feeds.conf.default（按需取消注释并替换为目标仓库）：
          # echo "src-git extra https://github.com/<owner>/<repo>.git" >> feeds.conf.default

          # 【方式 B】直接克隆单个第三方插件仓库到 package/custom/：
          # mkdir -p package/custom
          # git clone --depth=1 https://github.com/<owner>/<plugin-repo>.git package/custom/<plugin-repo>
          true

      - name: Update & install feeds
        working-directory: zwrt
        run: |
          ./scripts/feeds update -a
          ./scripts/feeds install -a

      - name: Apply .config
        env:
          CONFIG_FILE: ${{ inputs.config_file || 'configs/my.config' }}
          ENABLE_CCACHE: ${{ github.event_name != 'workflow_dispatch' || inputs.enable_ccache }}
          ALL_KMODS: ${{ inputs.all_kmods || false }}
        run: |
          cp "${CONFIG_FILE}" zwrt/.config
          if [ "${ENABLE_CCACHE}" = "true" ]; then
            printf '\nCONFIG_DEVEL=y\nCONFIG_CCACHE=y\n' >> zwrt/.config
          fi
          if [ "${ALL_KMODS}" = "true" ]; then
            echo "CONFIG_ALL_KMODS=y" >> zwrt/.config
          fi
          cd zwrt
          make defconfig

      - name: Download sources
        working-directory: zwrt
        run: |
          make download -j$(nproc)
          find dl -size -1024c -exec rm -f {} \;

      - name: Build firmware
        working-directory: zwrt
        env:
          ENABLE_CCACHE: ${{ github.event_name != 'workflow_dispatch' || inputs.enable_ccache }}
        run: |
          if [ "${ENABLE_CCACHE}" = "true" ]; then
            CCACHE_DIR="$PWD/.ccache" ccache -z || true
          fi
          make -j$(nproc) || make -j1 V=s
          if [ "${ENABLE_CCACHE}" = "true" ]; then
            echo "===== ccache 命中率统计 ====="
            CCACHE_DIR="$PWD/.ccache" ccache -s || true
          fi

      - name: Collect artifacts
        env:
          ALL_KMODS: ${{ inputs.all_kmods || false }}
        run: |
          mkdir -p release
          find zwrt/bin/targets/zte/zx279133 -maxdepth 1 -type f -exec cp -v {} release/ \;
          if [ "${ALL_KMODS}" = "true" ] && [ -d zwrt/bin/targets/zte/zx279133/packages ]; then
            tar -C zwrt/bin/targets/zte/zx279133 -cf - packages | zstd -T0 -9 -o release/zwrt-kmods-packages.tar.zst
          fi
          ls -lh release/

      - name: Publish GitHub Release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ steps.zwrt.outputs.tag }}
          name: "ZWRT ${{ steps.zwrt.outputs.tag }}"
          body: |
            - Source: `fxfall/ZWRT@next` (`${{ steps.zwrt.outputs.sha }}`)
            - Config: `${{ inputs.config_file || 'configs/my.config' }}`
          files: release/*
```

---

## 4. 关于 `ccache` 编译加速的说明与避坑点

首次编译需要生成完整缓存（约 45～90 分钟），**从第二次编译起**（无论是同步 `fxfall/ZWRT` 新提交，还是增减一两个插件），命中 `zwrt/.ccache` 与 `zwrt/dl` 后通常可缩短至 **15～25 分钟**。

上面工作流已经帮你处理好了 4 个最容易踩的坑：

1. **必须同时写 `CONFIG_DEVEL=y` 和 `CONFIG_CCACHE=y`**：在 OpenWrt/ZWRT 的 Kconfig 中，`CCACHE` 挂在 `if DEVEL` 下，漏写 `CONFIG_DEVEL=y` 会被 `make defconfig` 静默清掉。
2. **必须设置 `CCACHE_COMPILERCHECK=content`**：GitHub Actions 每次会重建交叉编译工具链，生成的 `gcc` 二进制时间戳不同；若沿用默认 `mtime` 检查会导致目标代码缓存全部失效，改为按内容哈希校验后才能稳定高命中。
3. **动态 `key` + `restore-keys` 增量更新**：`key` 末尾带 `${{ github.run_id }}`，每次构建先通过 `restore-keys` 恢复上一次的缓存，构建结束后自动保存最新增量缓存（如果把 `key` 写死，GitHub Actions 命中后不会回写新编译的对象）。
4. **控制缓存体积避免撞上 10 GB 上限**：GitHub Actions 每个仓库免费缓存总额为 **10 GB**，工作流通过 `CCACHE_MAXSIZE: 4G` 限制单份缓存大小；如果频繁编译触发旧缓存堆积，可在仓库 **Actions → Caches** 页面手动清理旧条目（GitHub 也会按 LRU 自动回收过期缓存）。

> **本地 Linux / WSL 编译同样适用**：在 `.config` 中加入 `CONFIG_DEVEL=y` 和 `CONFIG_CCACHE=y`（或在 `make menuconfig` 中进入 `Advanced configuration options (for developers)` → 勾选 `Use ccache`），缓存默认保存在源码根目录的 `.ccache/` 下。

---

## 5. 如何添加插件（内置插件 & 第三方插件）

### 方式一：添加 ZWRT 内置或官方 Feeds 已有插件
只需要在 `configs/my.config` 里新增一行：
```ini
CONFIG_PACKAGE_<包名>=y
```
例如要添加 `luci-app-upnp` 和 `luci-app-wol`：
```ini
CONFIG_PACKAGE_luci-app-upnp=y
CONFIG_PACKAGE_luci-app-wol=y
```
如果某个默认插件不想编进固件，则写 `# CONFIG_PACKAGE_<包名> is not set`。

### 方式二：添加第三方社区插件
1. 在 `.github/workflows/build-zwrt.yml` 的 **`Add custom feeds / plugins`** 步骤中，按需添加：
   - **Feed 源形式**：`echo "src-git <名称> https://github.com/<作者>/<仓库>.git" >> feeds.conf.default`
   - **单插件形式**：`git clone --depth=1 https://github.com/<作者>/<插件仓库>.git package/custom/<插件名>`
2. 在 `configs/my.config` 中追加对应包名：
   ```ini
   CONFIG_PACKAGE_<第三方插件包名>=y
   ```
> 注意：ZWRT 使用的是 **ImmortalWrt 25.12（`apk` 包管理）+ Linux 7.3.8 内核**，选用第三方插件时请确认该插件支持 OpenWrt 24.10 / 25.12（尤其是 LuCI JS 视图、nftables / `fw4` 与较新内核）。

### 方式三：如何可视化选包并生成精简 `.config`
如果你不确定具体包名，可以在本地 Linux / WSL 环境拉取源码并安装 feeds 后运行：
```bash
make menuconfig
./scripts/diffconfig.sh > my.config
```
把生成的精简 `my.config` 上传到你仓库的 `configs/` 目录即可。

---

## 6. 触发编译、下载固件与在线升级

1. 打开自己仓库的 **Actions** 页面 → 左侧选择 **Build ZWRT Firmware** → 点击 **Run workflow** 开始编译。
2. 在构建日志的 `Build firmware` 步骤末尾可以看到 `ccache 命中率统计`（确认 `Hits` 正常生效）。
3. 编译完成后，进入仓库右侧 **Releases** 页面，即可下载对应机型的刷机包、`sha256sums` 与 `.manifest` 清单。
4. **在线升级（OTA）**：如果在配置中勾选了 `CONFIG_PACKAGE_luci-app-fwupdate=y`，在路由器 LuCI 界面里将固件升级插件的目标仓库改为 `<你的用户名>/<你的仓库名>`，以后每次 Actions 发布新 Release 后即可在网页端一键检测并升级。

---

## 7. 进阶：保留 Lite 精简固件 + 自建专属 `kmod` 软件源

如果你希望固件本身尽量精简，同时又能在刷机后用 `apk add` 按需安装各种 `kmod-*`：

1. 在运行工作流时勾选 **`all_kmods`**（相当于在 `.config` 中追加 `CONFIG_ALL_KMODS=y`，所有内核模块都会被编译为 `m` 而不打入固件镜像，且与当次构建的固件**共享同一签名密钥与 `vermagic`**）。
2. 编译完成后，Release 中会附带 `zwrt-kmods-packages.tar.zst`（解压后为 `packages/` 目录，包含索引 `packages.adb` 与全部 `kmod-*.apk`）。
3. 将解压后的 `packages/` 目录放到你自己的 **GitHub Pages**（或局域网任意 HTTP 文件服务）。
4. 在路由器 `/etc/apk/repositories.d/customfeeds.list` 中添加一行指向该索引：
   ```text
   https://<你的用户名>.github.io/<仓库名>/packages/packages.adb
   ```
5. 执行 `apk update && apk add <包名>` 即可按需安装与当前内核完全匹配的模块。
