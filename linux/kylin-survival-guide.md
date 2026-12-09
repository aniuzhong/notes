# 银河麒麟 (V10)

- [银河麒麟 (V10)](#银河麒麟-v10)
  - [系统安装 (**重要踩坑经验**)](#系统安装-重要踩坑经验)
    - [**锁源** (麒麟软件商店会偷改 apt 源)](#锁源-麒麟软件商店会偷改-apt-源)
    - [系统崩溃复盘 (重要教训)](#系统崩溃复盘-重要教训)
  - [NVIDIA 闭源驱动 + CUDA 安装经验总结](#nvidia-闭源驱动--cuda-安装经验总结)
  - [使用 N 卡调用 VAAPI 进行视频硬件加速](#使用-n-卡调用-vaapi-进行视频硬件加速)
  - [系统设置](#系统设置)
    - [配置 Present Windows 全局总览](#配置-present-windows-全局总览)
    - [多桌面](#多桌面)
  - [软件支持情况](#软件支持情况)
    - [Flatpak](#flatpak)
    - [Steam](#steam)
    - [Google Chrome](#google-chrome)
    - [VSCode](#vscode)
    - [微信](#微信)
  - [WPS 365](#wps-365)
    - [OBS Studio](#obs-studio)
    - [yazi](#yazi)
    - [v2rayN](#v2rayn)
    - [企业微信](#企业微信)

未激活 ≠ 功能阉割。现状继续用完全没问题。

## 系统安装 (**重要踩坑经验**)

1. 装机时需要断网，不插 N 卡
2. 应用全部反选
3. 不能使用 `sudo apt update`
4. 不能使用 `sudo apt upgrade`
5. 进入系统后锁源
6. 尽量少地使用 `sudo apt install`

### **锁源** (麒麟软件商店会偷改 apt 源)

- 元凶:`kylin-software-center-plugin-synchrodata` 的用户级定时器 **kylin-software-center.timer**,登录 1 分钟后从服务器同步数据(往源里塞 bugfix-limit 等仓库)

```shell
# 断网、拔 N 卡，安装完成后
# （可选）恢复模式 root shell，或进图形后 1 分钟内:
sudo systemctl stop kylin-system-updater.service kylin-unattended-upgrades.service
sudo systemctl mask kylin-source-update.service kylin-system-updater.service kylin-unattended-upgrades.service
sudo mv /usr/bin/kylin-source-update /usr/bin/kylin-source-update.bak
sudo chattr +i /etc/apt/sources.list /etc/apt/sources.list.d
```

### 系统崩溃复盘 (重要教训)

- 曾用 **docker 26.1.3**(ESM 源版)且 `systemctl enable docker` 开机自启
- 表现:网络断 → 重启 → 进不了图形界面
- 原因推断:dockerd 开机自启时重建网桥 + 操作 iptables/nftables,在 5.10 老内核上搅乱网络栈,波及桌面登录链路
- **对策:docker 全家( docker.service / docker.socket / containerd.service)全部 systemctl disable,不开机自启**
- 附带认知:麒麟基础仓库的 **docker.io 20.10.7 与 5.10 内核年代匹配**，26.1.3 版本是错配（见**锁源**）

## NVIDIA 闭源驱动 + CUDA 安装经验总结

> 机器：HP Z2 工作站，Intel UHD 630（核显）+ NVIDIA Quadro RTX 4000

1. 装驱动前 BIOS 打开集显，插入 NVIDIA 显卡。
2. 装驱动时可用用集显亮屏，安装 NVIDIA 驱动。
3. 验证驱动可用后，关闭集显（避免奇怪错误）。

经过验证的驱动版本:

- cuda_12.8.1_570.124.06_linux.run

## 使用 N 卡调用 VAAPI 进行视频硬件加速

以下条件均需要正确满足

- VA-API 标准接口
- libva VA-API 的实现库
- NVIDIA 驱动
- nvidia-vaapi-driver 开源软件，在 Linux 系统中为 NVIDIA GPU 提供 VA-API 接口支持

## 系统设置

### 配置 Present Windows 全局总览

> 单独按一下 <kbd>Super</kbd> 键 (按下再松开，中间不搭配其他键) → 弹出 Present Windows 全局总览，**所有桌面**里的窗口铺开，方便找到并点击切换。

### 多桌面

- <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>→</kbd>
- <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>←</kbd>

## 软件支持情况

### Flatpak

[自编译便携版](https://gitee.com/aniuzhong/flatpak-1.18.6-kylin-v10-x86_64)

### Steam

```shell
flatpak install --user -y flathub com.valvesoftware.Steam
```

### Google Chrome

> 在 Kylin（NVIDIA+UKUI）上跑**官方 Chrome + 登录 Google 账号 + 书签同步**。结论是**官方 deb 灰屏、CfT 不能同步，只能走 flatpak `com.google.Chrome`**。

```shell
flatpak install --user -y flathub com.google.Chrome
```

### VSCode

- 官方 deb 可安装版本：
  - code_1.134.0-1787078834_amd64.deb
  - ...
  - code_1.149.0-1796167719_amd64.deb

- Flatpak
  ```shell
  flatpak install --user -y flathub com.visualstudio.code
  ```

### 微信

- Flatpak
  ```shell
  flatpak install --user -y com.tencent.WeChat
  ```

- [官方 deb 下载地址](https://linux.weixin.qq.com/en)

## WPS 365

```shell
flatpak install --user -y flathub cn.wps.wps_365
```

### OBS Studio

> apt 源版本低，编译成本高

```bash
flatpak install --user -y com.obsproject.Studio
```

### yazi

```bash
# 1. 下载 musl 静态版 (走 gh-proxy 镜像，也可以直连 GitHub release 试试运气)
cd /tmp
curl -sL --max-time 120 -o yazimusl.zip \
  "https://gh-proxy.com/https://github.com/sxyazi/yazi/releases/download/v26.9.1/yazi-x86_64-unknown-linux-musl.zip"

# 2. 解压
unzip -q -o yazimusl.zip -d yazimusl

# 3. 安装到 ~/.local/bin（无需 sudo，已在 PATH 中）
mkdir -p ~/.local/bin
cp /tmp/yazimusl/yazi-x86_64-unknown-linux-musl/{yazi,ya} ~/.local/bin/

# 4. 验证
yazi --version
```

### v2rayN

当前最新版 7.21.2 下载 `v2rayN-linux-64.zip` 可运行，`deb` 版本安装不上。

### 企业微信

[个人移植版](https://gitee.com/aniuzhong/wecom-kylin-v10)
