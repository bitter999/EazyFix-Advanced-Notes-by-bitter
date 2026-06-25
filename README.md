# EazyFix-Advanced-Notes-by-bitter
EazyFix-12.91-Deployment-Guide

# Eazy Fix 12.91 离线部署、激活与环境兼容性技术指南
### ✍️ 原创教程 by bitter

本教程由 **bitter** 独立研究并撰写，旨在分析 `EazyFix12.91` 在 Windows 11/10 复杂多引导驱动环境下的离线部署行为与兼容性逻辑。本仓库仅供个人网络安全技术研究交流，**不提供**任何版权软件、注册机或补丁文件的分发。请支持并购买正版商业软件。

---

## ⚙️ 环境说明与前置准备
1. 本文分析基于 `EazyFix12.91` 离线验证机制。
2. 涉及的第三方研究工具为 `Horizon.DataSys.Software.Keymaker`（v1.8 / v1.9）。

## 🛠️ 离线部署与激活核心步骤

### 第一步：组件 RSA 签名行为修补 (RSA Patch)
1. 运行 `Horizon.DataSys.Software.Keymaker` 辅助工具。
2. 在 **Software** 列表中选择 **Eazy Fix 12**。
3. 点击 **Patch RSA** 按钮。
4. 在文件选择框中，定位到本地的 `EazyFix12.91` 安装包解压目录，依次对 `x64` 和 `x86` 目录下的 **`ShdApi.dll`** 核心动态链接库进行修补。
5. 界面提示 `Success` 即代表补丁成功。

### 第二步：阻止官方服务器联网验证 (Hosts 路由重定向)
1. 在辅助工具界面中，点击 **Patch Hosts** 按钮。
2. 工具会自动将官方的激活验证域名写入到系统本地的 `C:\Windows\System32\drivers\etc\hosts` 文件中，通过本地回路阻断软件在安装过程中的反弹联网行为。

### 第三步：执行安装与本地机器码提取
1. 进入 `EazyFix12.91` 目录，右键点击安装程序（如 `x64` 主文件），选择 **以管理员身份运行**。
2. 按照向导进行常规安装，直到进入填写 **产品ID (Product ID)** 的界面。
3. 复制辅助工具上生成的 **Product ID** 并粘贴填入，点击确定。
4. **🚨 关键防呆细节（bitter 特别提醒）：** 此时界面上会根据当前硬件指纹动态生成一串非常长的离线验证码（Activation Code）。**请务必立刻将其点击 `Copy Code` 并完整保存到本地的记事本 `.txt` 文件中！** 
   * *原因：接下来的安装过程会导致电脑强制重启，如果不提前保存这串属于你当前机器的验证码，重启后将无法进行离线激活！*

### 第四步：完成离线注册
1. 电脑自动重启并重新进入 Windows 桌面。
2. 打开 Eazy Fix 12 主程序，系统会提示未激活。
3. 激活方式选择 **离线激活 (Offline Activation)**。
4. 打开你刚刚保存在记事本中的验证码，将其完整粘贴进去。
5. 按照提示点击下一步，系统会再次自动重启以加载底层磁盘驱动。
6. 再次开机后，打开软件即可看到已显示**永久激活 (Fully Activated)**。

## ⚠️ 复杂环境兼容性补充（针对 WSL 2 / 虚拟机用户）
* 如果您的宿主机上启用了 **WSL 2 (Windows Subsystem for Linux)** 或 **VMware/VirtualBox**，在安装向导中请**务必选择“多启动系统安装” (Multi-boot installation)**。如果选择典型安装，Eazy Fix 的独占磁盘驱动可能会锁定 MBR/GPT 引导，导致 Hyper-V 虚拟化引擎失效。
* 建议在激活成功后，立刻创建第一个初始快照（Base Snapshot）作为安全生命线。
