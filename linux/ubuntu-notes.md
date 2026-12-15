# Ubuntu 26.04 LTS

- [Ubuntu 26.04 LTS](#ubuntu-2604-lts)
  - [系统设置](#系统设置)
    - [中文输入法](#中文输入法)
  - [应用管理](#应用管理)
    - [**Visual Studio Code**](#visual-studio-code)
    - [**v2rayN**](#v2rayn)
    - [**Google Chrome**](#google-chrome)
    - [**ZCode**](#zcode)
    - [**CodeBuddy**](#codebuddy)
    - [**TRAE CN**](#trae-cn)
    - [**微信**](#微信)
    - [**企业微信**](#企业微信)
    - [OBS Studio](#obs-studio)
      - [OBS 的 NDI|HX 解码（FFmpeg 7）](#obs-的-ndihx-解码ffmpeg-7)
    - [**yazi**](#yazi)
    - [**OpenCode**](#opencode)
    - [**Devin**](#devin)

## 系统设置

### 中文输入法

1. `Settings` > `Region & Language` > `Manage Installed Languages` > `Install / Remove Languages...` > `Chinese (Simplified)`
2. 重新登录
3. `Settings` > `Keyboard` > `Add Input Source` > `Chinese (Intelligent Pinyin) `

## 应用管理

| 软件 | 安装方式 | 打包风格 | 安装位置 | 更新方式 |
|------|----------|----------|----------|----------|
| VS Code | 官方 apt 源 | Microsoft 官方 .deb，经典 FHS 布局 | `/usr/share/code` | apt upgrade 自动 |
| Google Chrome | 官方 apt 源 | Google 官方 .deb，装到 `/opt`，自带仓库 key | `/opt/google/chrome` | apt upgrade 自动 |
| v2rayN | GitHub 官方 .deb，手动安装 | 自包含 .NET/Avalonia 应用，`/opt` 布局，无 apt 源 | `/opt/v2rayN` | 下载新 deb 覆盖安装 |
| ZCode | 官方 .deb | Electron 应用，`/opt` 布局，非 setuid 沙箱 + AppArmor zcode profile | `/opt/ZCode` | 下载新 deb 覆盖安装 |
| 微信 | 官方 .deb | 腾讯官方 Electron 系，`/opt` 布局，AppArmor com.tencent.wechatappex | `/opt/wechat` | 下载新 deb 覆盖安装 |
| CodeBuddy CN | 官方 .deb，手动安装 | VS Code fork（内核 1.122.1），`/usr/share` 布局，setuid sandbox，无 AppArmor | `/usr/share/buddycn` | 应用内检查 → 浏览器下 deb → 手动安装 |
| Trae CN | 官方 .deb，手动安装 | VS Code fork（内核 1.107.1），`/usr/share` 布局，setuid sandbox + AppArmor trae-cn | `/usr/share/trae-cn` | 应用内检查 → 浏览器下 deb → 手动安装 |
  
### [**Visual Studio Code**](https://code.visualstudio.com)

**用 Microsoft 官方 apt 源安装 .deb 包**

- 由 apt 统一管理升级
- 无沙箱限制

### [**v2rayN**](https://github.com/2dust/v2rayN)

**v2rayN 在 Ubuntu 上的标准做法是安装官方 .deb**

- 程序装在 `/opt`，配置写到用户目录

### [**Google Chrome**](https://www.google.com/chrome)

**Google 官方 apt 源 + google-chrome-stable**

### [**ZCode**](https://zcode.z.ai/cn)

**ZCode 在 Ubuntu 上的标准做法是安装官方 .deb**

- 程序装在 `/opt`，配置写到用户目录

### [**CodeBuddy**](https://www.codebuddy.cn)

**CodeBuddy 在 Ubuntu 上的标准做法是安装官方 .deb**

### [**TRAE CN**](https://www.codebuddy.cn)

**TRAE CN 在 Ubuntu 上的标准做法是安装官方 .deb**

### [**微信**](https://linux.weixin.qq.com)

**微信在 Ubuntu 上的标准做法是安装官方 .deb**

- 程序装在 `/opt`，配置写到用户目录

### [**企业微信**](https://github.com/pujx233/wecom-linux)

**使用开源项目 `pujx233/wecom-linux`**

### OBS Studio

- 下载 NDI SDK Linux 包：`Install_NDI_SDK_v6_Linux.tar.gz`（https://downloads.ndi.tv/SDK/NDI_SDK_Linux/Install_NDI_SDK_v6_Linux.tar.gz）
- 解压并运行安装脚本：`tar -xzf Install_NDI_SDK_v6_Linux.tar.gz && ./Install_NDI_SDK_v6_Linux.sh`，按提示 `y` 接受 EULA；它会生成 `NDI SDK for Linux/` 并补齐 `lib*.so*` 软链。
- 把 SDK 目录移到固定位置：`mv "$HOME/NDI SDK for Linux" "$HOME/ndi-sdk"`；OBS 要用的运行库在 `~/ndi-sdk/lib/x86_64-linux-gnu`。
- OBS 的 NDI 插件（DistroAV）不装 `/usr/local`，通过环境变量 `NDI_RUNTIME_DIR_V6` 把该值当目录扫描 `libndi.so.*`。
- 配置：
  - `~/.config/environment.d/ndi.conf`：`NDI_RUNTIME_DIR_V6=/home/aniu/ndi-sdk/lib/x86_64-linux-gnu`（桌面图标/登录会话，重新登录生效）
  - `~/.bashrc`：`export NDI_RUNTIME_DIR_V6="/home/aniu/ndi-sdk/lib/x86_64-linux-gnu"`（终端立即生效）
- 依赖 Avahi：`sudo apt install avahi-daemon libavahi-client3 libavahi-common3`。
- 验证：OBS 日志应出现 `load_ndilib: Found '/home/aniu/ndi-sdk/lib/x86_64-linux-gnu/libndi.so.6'`。

#### OBS 的 NDI|HX 解码（FFmpeg 7）

- NDI 6.4 Linux 收到 NDI|HX（H.264/H.265）时，会按 SONAME 加载 FFmpeg 7：`libavcodec.so.61` + `libavutil.so.59`；Ubuntu 26.04 系统是 FFmpeg 8（`libavcodec.so.62` / `libavutil.so.60`），对不上时 NDI 只显示静态错误图：`Video decoder not found. Please visit ndi.video/formats...`。
- **不要**把系统 FFmpeg 8 软链接成 `.61` / `.59`。FFmpeg 8 删除了 `AVCodecContext.ticks_per_frame`，`width` / `height` / `pix_fmt` 等字段偏移已变。
- 正确做法：在 `~/ndi-sdk/lib/x86_64-linux-gnu/` 放一份真正的 FFmpeg 7（`libavcodec.so.61` + `libavutil.so.59`）。`libndi` 的 `$ORIGIN` rpath 会优先加载同目录下的库，系统 FFmpeg 8 不受影响。
- 构建要点（FFmpeg 7.1.6，只启 H.264/H.265/AAC 解码 + NASM x86 汇编）；下载并解压源码后，在源码目录执行：
  ```bash
  ./configure --prefix=/tmp/ffmpeg7 \
    --libdir="$HOME/ndi-sdk/lib/x86_64-linux-gnu" \
    --enable-shared --disable-static --enable-rpath \
    --disable-programs --disable-doc --disable-everything --disable-autodetect \
    --disable-avdevice --disable-avformat --disable-avfilter \
    --disable-swscale --disable-swresample --disable-postproc --disable-network \
    --disable-hwaccels --disable-vaapi --disable-vdpau \
    --disable-xlib --disable-libdrm --disable-nvdec \
    --enable-decoder=h264,hevc,aac,aac_latm --enable-parser=h264,hevc,aac
  make -j"$(nproc)"
  cp -f libavcodec/libavcodec.so.61 libavutil/libavutil.so.59 \
    "$HOME/ndi-sdk/lib/x86_64-linux-gnu/"
  ```
  - 重装 NDI SDK 后需要重新拷贝这两个库。
- OBS 的 DistroAV 通过 `NDI_RUNTIME_DIR_V6` 使用该目录，所以把 FFmpeg 7 放在 `libndi.so.6` 旁边对 OBS 同样生效，HX 源不再显示错误图。
- **Linux 上 NDI 不支持 GPU 硬解码**：`libndi.so` 只调用 `avcodec_find_decoder` / `avcodec_open2` / `avcodec_send_packet` / `avcodec_receive_frame` 等软件解码 API，没有 VAAPI/NVDEC/CUDA 的 `av_hwdevice_ctx_create`；官方文档也写明 Linux 为 software-only。想用 GPU 只能改用 NDI Advanced SDK 的 compressed pass-through，自己接 VAAPI/NVDEC。

### [**yazi**]()

安装到 `~/.local/bin`，依赖工具

```shell
sudo apt install 7zip fd-find fzf ripgrep zoxide chafa wl-clipboard xclip
```

下载 MesloLGS NF 官方 Release zip →  ~/.local/share/fonts

### [**OpenCode**]()

### [**Devin**]()
