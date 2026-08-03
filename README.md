# OpenWrt mwan3 (nftables) 自动编译工作流

本仓库提供基于 GitHub Actions 的 OpenWrt `mwan3` (nftables 版本) 及 `luci-app-mwan3` 的 IPK 自动构建脚本。使用官方 SDK 进行离线交叉编译，极速且不依赖完整的 OpenWrt 源码编译环境。

> **注意**：适用于 OpenWrt 23.05 / 24.10 及更新版本（基于 nftables / fw4 架构）。

---

## 🛠️ 功能特性

* **指定版本构建**：支持自由选择 OpenWrt 版本（默认 `24.10.8`）。
* **多架构支持**：支持选择 `x86/64`、`ramips/mt7621`、`rockchip/armv8` 等任意目标 CPU 平台。
* **干净产物**：自动剔除 `*-dbgsym_*.ipk` 调试符号包，仅保留核心安装文件。
* **语言包包含**：自动编译 `mwan3`、`luci-app-mwan3` 及其中文语言包 `luci-i18n-mwan3-zh-cn`。

---

## 🚀 使用方法

### 手动触发编译（Workflow Dispatch）

1. 进入当前仓库的 **Actions** 选项卡。
2. 在左侧选择 **Build mwan3 nftables & LuCI IPK**。
3. 点击右侧 **Run workflow** 下拉菜单：
   * **OpenWrt 版本号**：填写所需的版本（如 `24.10.0` 或 `24.10.3`）。
   * **目标架构 CPU 平台**：填写目标架构（如 `x86/64`、`ramips/mt7621`、`rockchip/armv8`）。
4. 点击 **Run workflow** 开始运行。
5. 编译完成后，在工作流详情页底部的 **Artifacts** 处下载打包好的 IPK 压缩包。

---

## 📦 安装说明

下载并解压 `.ipk` 文件上传到路由器，或在终端中运行以下命令进行安装：

```bash
# 更新软件源依赖
opkg update

# 安装 mwan3 核心及其 LuCI 界面
opkg install mwan3_*.ipk
opkg install luci-app-mwan3_*.ipk
opkg install luci-i18n-mwan3-zh-cn_*.ipk
```

## 🔗 上游代码源

* 核心逻辑: [dl12345/mwan3](https://www.google.com/search?q=https://github.com/dl12345/mwan3)
* LuCI 界面: [dl12345/luci-app-mwan3](https://www.google.com/search?q=https://github.com/dl12345/luci-app-mwan3)



