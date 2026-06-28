# OpenAI Codex CLI/App 国内安装教程，包含安装包下载、国内镜像配置、API配置及常见问题解决。

本教程面向国内用户，涵盖 **Codex Desktop App** 的下载、安装、API Key 配置及使用方法，支持 macOS 和 Windows 系统。

---

## 1. Codex Desktop App 下载方法

### 1.1 macOS 下载方式
macOS 用户最方便，直接打开下载安装使用：
[Codex.dmg 下载链接](https://persistent.oaistatic.com/codex-app-prod/Codex.dmg)

### 1.2 Windows 下载方式
Windows 用户可以通过微软官方链接下载安装：

**Codex Desktop App Windows 官方下载地址**  
[Microsoft Store 链接](https://apps.microsoft.com/detail/9plm9xgg6vks?hl=zh-cn&gl=US)

打开链接后，点击下载，按照微软官方工具提示完成安装。安装完成后，软件一般会自动打开。

---

## 2. 安装完成后为什么还不能直接使用

很多用户安装完成后发现，软件并不能立刻使用。这是因为 **Codex Desktop App 还需要先配置 API Key**。

- 如果你以前使用过 **Codex CLI**，桌面版通常会直接读取已有配置，不需要重复设置。  
- 如果没有配置过，则需要手动设置一次 API Key。

---

## 3. 如何配置 API Key

对于国内用户，推荐使用中转平台获取 API Key。提供的地址为：

[Codex 国内中转注册地址](https://codex.dakeai.cc/register?promo=DKAI)

注册并登录后，按照平台教程完成以下操作：

1. 创建自己的 API 密钥  
2. 点击“使用密钥”  
3. 选择对应系统（Windows/macOS）

例如：

- **Windows 用户选择：Windows PowerShell**

然后把页面提供的脚本复制下来，按照说明操作：

1. 打开 **PowerShell**  
2. 粘贴脚本并执行  
3. 完成覆盖配置

配置成功后，打开刚刚安装的 **Codex Desktop App**，随便发送一条消息进行测试。如果能正常回复，就说明已经可以使用了。

![Codex Desktop App 桌面版下载安装、配置 Key 与设置中文语言教程](https://dk82.com/wp-content/uploads/2026/03/b2da74cfac191230-1024x606.png)

