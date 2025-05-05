准备工作
下载 tun.exe
 确保你已从官方或可信来源获取了 tun.exe 可执行文件，并将其放置在 %windir%\system32\ 目录下，确保系统路径可访问。
获取你的 Token
 登录 TUN·PUB 的管理平台，获取属于你的认证 Token，用于身份验证和绑定设备。
管理员权限运行 CMD 或 PowerShell
 所有操作都需要管理员权限，请右键点击“命令提示符”或“PowerShell”，选择“以管理员身份运行”。
🔧 将 TUN·PUB 注册为系统服务（带 Token 参数）
使用 sc.exe 工具创建服务时，可以在 binpath= 后面添加命令行参数，包括 --token 来指定你的认证信息。

✅ 完整命令如下：
sc.exe create "tun" binpath= "%windir%\system32\tun.exe --token 你的token" start= auto & sc start "tun"
🔍 命令解释：
sc.exe create "tun"：创建名为 tun 的服务；
binpath= "%windir%\system32\tun.exe --token 你的token"：指定服务程序路径并传入 Token；
start= auto：设置服务为“自动启动”；
& sc start "tun"：立即启动该服务；
你的token：请替换为你从平台获取的真实 Token 字符串。
⚠️ 注意：
binpath= 等号后必须有一个空格；
Token 中如果包含特殊字符（如空格、引号），建议用英文双引号包裹整个路径及参数，例如：
📋 查看服务状态
要确认服务是否正常运行，可以使用：

cmd
深色版本
sc query "tun"
也可以打开“服务管理器”（按下 Win + R，输入 services.msc 回车），查找名称为 tun 的服务。

🛑 停止与删除服务（可选）
停止服务：
cmd
sc stop "tun"
删除服务：
cmd
sc delete "tun"
✅ 总结
通过上述步骤，你可以将 TUN·PUB 快速部署为 Windows 系统服务，并通过命令行参数直接传入 Token 实现自动连接和认证，无需额外配置文件。

完整推荐命令如下：

cmd
sc.exe create "tun" binpath= "%windir%\system32\tun.exe --token 你的token" start= auto
sc start "tun"