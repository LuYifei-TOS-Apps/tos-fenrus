# Fenrus for TOS

Install the package for your NAS architecture on TOS 7 with Docker Engine. Open Fenrus from the desktop or visit `http://<NAS IP>:19257` on a trusted network. Choose local username and password authentication on the initial configuration page, create an administrator, and sign in.

In settings, create a group of links or apps and add it to a dashboard. The directory mounted at `/app/data` contains the dashboard database, configuration, files and encryption keys. Stop the service before backing up this directory. Back it up before uninstalling with **Delete data**.

[Upstream documentation](https://github.com/revenz/Fenrus#readme) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

请在已安装 Docker Engine 的 TOS 7 上选择对应 NAS 架构的安装包。从 TOS 桌面打开 Fenrus，或在可信网络访问 `http://<NAS IP>:19257`。在首次配置页选择本地账号和密码认证，创建管理员后登录。

可在设置中把应用和链接分组，再把分组添加到仪表盘。挂载到 `/app/data` 的目录保存数据库、配置、文件和加密密钥。请停止服务后备份该目录，并在选择删除数据卸载前保留备份。

[上游说明](https://github.com/revenz/Fenrus#readme) · [隐私政策](PRIVACY.md)
