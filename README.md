OCI Always Free Arm (A1.Flex) 虚拟机创建器
尝试创建 OCI 虚拟机

本仓库包含一个 GitHub Actions 工作流，它会自动尝试在你的 Oracle Cloud Infrastructure（OCI）账户中开通一台"Always Free"的 VM.Standard.A1.Flex（Arm）计算实例。

之所以需要这样做，是因为"Always Free" Arm 实例是非常热门的资源，经常因需求过高而不可用，导致出现 Out of host capacity.（主机容量不足）错误。你可以尝试升级到按需付费（Pay As You Go）套餐，这样拿到可用实例的概率会高很多。但请务必保持在免费额度之内，并经常检查你的费用。

功能特性
全自动：完全在 GitHub Actions 内运行。你不需要在本地机器上运行任何东西。

持久化：工作流按 10 分钟的计划定时运行，持续重试，直到成功开通你的虚拟机。

安全：所有敏感凭证、密钥和 ID 都存储在加密的 GitHub Secrets 中。仓库本身不包含任何私人信息，可以安全地设为公开。

快速：利用 GitHub 的缓存来存储 oci-cli 的安装，因此后续运行会快很多。

信息丰富：每次尝试都会向 Discord 频道发送详细通知，展示完整的成功或错误日志（例如 "Out of host capacity"）。

使用方法
要使用本项目，你需要 Fork 本仓库，并将你的 OCI 凭证设置为 GitHub Secrets。

前提条件
一个 Oracle Cloud Infrastructure（OCI）"Always Free"账户。

一个 GitHub 账户。

一个用于接收通知的 Discord 服务器/频道。

第 1 步：Fork 本仓库
点击本页面右上角的 "Fork" 按钮。这会在你自己的 GitHub 账户中创建本仓库的副本。以下所有步骤都在你的 fork 上进行。

第 2 步：生成你的 OCI API 凭证
这是最详细的一步。你需要从 OCI 账户和你的电脑上收集 11 项信息。

A. 核心 ID（租户、用户、区域）
登录你的 OCI 控制台。

租户 OCID：点击你的个人资料图标（右上角）-> Tenancy: [你的租户名称]。
复制 OCID 值。这就是你的 OCI_CLI_TENANCY。
注意：对于"Always Free"账户，这同时也是你的 COMPARTMENT_ID。

用户 OCID：点击你的个人资料图标 -> User Settings。
复制 OCID 值。这就是你的 OCI_CLI_USER。

区域标识符：查看控制台右上角（例如 "Singapore"）。
将鼠标悬停其上或点击它，找到标识符（例如 ap-singapore-1）。这就是你的 OCI_CLI_REGION。

B. OCI API 密钥（私钥与指纹）
在同一个 User Settings 页面，点击左侧菜单中的 "API Keys"。

点击 "Add API Key" 按钮。

选择 "Generate API Key Pair"。

点击 "Download Private Key"，保存 oci_api_key.pem 文件。不要丢失这个文件。

点击 "Add" 按钮。

会弹出一个 "Configuration File Preview"（配置文件预览）框。从这个框中复制 fingerprint（指纹）值。这就是你的 OCI_CLI_FINGERPRINT。

C. 虚拟机专用 ID（子网、镜像、可用域）
子网 ID：
进入 OCI 控制台菜单（☰）-> Networking -> Virtual Cloud Networks。
点击你的 VCN（通常有一个默认 VCN）。
点击左侧菜单中的 "Subnets"。
点击你的公有子网（例如 Public Subnet ...）。
复制子网的 OCID。这就是你的 SUBNET_ID。

可用域（AD）名称：
进入 OCI 控制台菜单（☰）-> Compute -> Instances。
点击 "Create Instance"。
在 "Placement"（放置）部分，查看 "Availability Domain"（可用域）下拉框。你很可能只有一个。
按原样精确复制其名称（例如 KClJ:AP-SINGAPORE-1-AD-1）。这就是你的 AD_NAME。

镜像 ID：
在同一个 "Create Instance" 页面，在 "Image and shape"（镜像和形状）部分，点击 "Change Image"。
选择 "Canonical Ubuntu"（或你选择的其他操作系统）。
点击镜像名称（例如 "Canonical Ubuntu 22.04"）。会滑出一个详情面板。
复制镜像的 OCID。这就是你的 IMAGE_ID。

你现在可以取消 "Create Instance" 向导了。

如果你仍然找不到镜像，请查看这个网站，根据区域选择你的镜像并复制其中提到的 ocid：https://docs.oracle.com/en-us/iaas/images/
将此 IMAGE_ID 设置到你的 action 环境变量中。

OCPU 和内存
本 action 的默认设置是开通 2 OCPU 和 12 GB 内存的实例。

你可以在 action 第 59 行修改：

text
--shape-config '{"ocpus":2,"memoryInGBs":12}' \
启动卷和名称
本 action 的默认设置是开通 100GB 启动卷，实例名为 coolify-vm。

你可以在 action 第 65 行修改启动卷大小：

text
--boot-volume-size-in-gbs 100' \
你可以在同一命令中修改实例名称（action 第 64 行）：

text
--display-name "coolify-vm"
D. 你的 SSH 公钥
这是你用来登录新服务器的密钥。

在你的电脑上打开终端。

检查你是否已有密钥：cat ~/.ssh/id_rsa.pub

如果显示了密钥：复制全部输出（以 ssh-rsa... 开头）。这就是你的 SSH_PUBLIC_KEY。

如果显示 "No such file"：运行 ssh-keygen -t rsa -b 2048。连按三次回车接受默认值。然后再次运行 cat ~/.ssh/id_rsa.pub 并复制密钥。

第 3 步：创建 Discord Webhook
打开你的 Discord 服务器。右键点击某个频道名称，点击 "Edit Channel"。

进入 "Integrations"（集成）标签页。

点击 "Webhooks" -> "New Webhook"。

给它起个名字（例如 "OCI Notifier"），然后点击 "Copy Webhook URL"。

第 4 步：配置 GitHub Secrets
进入你在 GitHub 上 fork 的仓库。

点击 "Settings" 标签页。

在左侧菜单中，点击 "Secrets and variables" -> "Actions"。

为下面列出的 11 个 secret 逐一 点击 "New repository secret" 按钮。

虚拟机 Secrets

OCI_COMPARTMENT_ID（值：第 2A 步中的租户 OCID）

IMAGE_ID（值：第 2C 步中的镜像 OCID）

OCI_SUBNET_ID（值：第 2C 步中的子网 OCID）

AD_NAME（值：第 2C 步中的可用域名称）

SSH_PUBLIC_KEY（值：第 2D 步中的 ssh-rsa... 密钥）

认证 Secrets

OCI_CLI_REGION（值：第 2A 步中的区域，例如 ap-singapore-1）

OCI_CLI_USER（值：第 2A 步中的用户 OCID）

OCI_CLI_TENANCY（值：第 2A 步中的租户 OCID）

OCI_CLI_FINGERPRINT（值：第 2B 步中的指纹）

OCI_CLI_KEY_CONTENT（值：用文本编辑器打开第 2B 步下载的 oci_api_key.pem 文件。复制从 -----BEGIN PRIVATE KEY----- 到 -----END PRIVATE KEY----- 的全部内容，粘贴到这里。）

通知 Secret

DISCORD_WEBHOOK_URL（值：第 3 步中从 Discord 复制的 URL）

第 5 步：运行工作流
一切就绪！现在你只需要启动这个流程。

进入你 fork 仓库的 "Actions" 标签页。

在左侧边栏中，点击 "Try to Create OCI VM"。

你会看到一条消息："This workflow has a workflow_dispatch event."。点击右侧的 "Run workflow" 按钮，然后再点一次 "Run workflow"。

这会启动第一次运行。从现在起，计划任务会每 10 分钟自动运行一次。你可以在 "Actions" 标签页查看每次运行的日志。每次尝试你也会在 Discord 收到通知。

🚨 关键：成功时该做什么
终有一天，你会在 Discord 收到绿色的 "success"（成功）通知。这意味着你的虚拟机已经创建成功！

一看到这个通知，你必须立即禁用该工作流。

进入你仓库的 "Actions" 标签页。

在侧边栏中点击 "Try to Create OCI VM"。

点击右侧的三点（...）菜单。

点击 "Disable workflow"（禁用工作流）。

如果你不这样做，该 action 会继续每 10 分钟运行一次，并尝试创建另一台虚拟机，这只会让你的日志刷满错误。

你的虚拟机正在 OCI 控制台中开通。你现在可以使用你提供的 SSH 密钥登录了。

许可证
本仓库基于 MIT 许可证提供。
