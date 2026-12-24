# 网络访问助手 v1.1.0

一个面向 Windows 的本地桌面程序，用来配置、验证和断开访问 **GitHub、X（Twitter）和 YouTube** 的网络连接。  
支持 **Cloudflare WARP（推荐，无需账号）**、**已有 WireGuard 配置**，以及 **本机 HTTP / SOCKS 代理**。

![网站访问页面](docs/screenshots/website.png)

> **本次交付时本机状态（2026-12-24）**
>
> - 已通过本程序安装官方 Cloudflare One Client（WARP）26.9.4083.0，WARP 当前已连接。
> - 真实网络测试均成功：GitHub 的 `git ls-remote` 成功，`x.com` 返回 HTTP 200，`www.youtube.com` 返回 HTTP 200。
> - 出口 IP 已变为 Cloudflare 地址；WARP 是全局隧道，浏览器访问 X 和 YouTube 也同样走这条连接。
> - 未设置 GitHub 专用 Git 代理；没有修改 hosts、系统证书或防火墙。
> - 如需立即停止，运行本程序，在“WARP（推荐）”页点击“断开 WARP”即可。

## 功能一览

| 页面 | 作用 |
| --- | --- |
| **网站访问** | 一次检查 GitHub、X（Twitter）、YouTube；可一键用默认浏览器打开；顶部显示总体状态 |
| **WARP（推荐）** | 自动下载、校验、安装官方 Cloudflare WARP，连接后全局加密（三个网站和浏览器都生效） |
| **WireGuard 配置** | 导入自己的 `.conf`，只管理独立的 `GitHubNetHelper` 隧道 |
| **本机代理** | 仅配置 Git 访问 `https://github.com` 的代理，不改系统代理 |

v1.1.0 相比初版新增了“网站访问”页、三站点真实网络检测和浏览器链接。WARP / WireGuard 原本就是系统级全局隧道，因此开启后 X 和 YouTube 无需额外配置。

## 立即使用

在 E 盘绿色版目录中双击 `GitHubNetHelper.exe`：

```text
E:\GitHubNetHelper\GitHubNetHelper.exe
```

1. 等顶部状态检查完成；默认“网站访问”页会分别显示 **GitHub / X（Twitter）/ YouTube** 状态。
2. **推荐流程**：如果顶部显示部分或全部网站不可访问，切到“WARP（推荐）”页，点击“安装并连接 WARP”。
3. 第一次会弹出本程序的说明，确认后 Windows 还会弹出用户账户控制（UAC），请选择“是”。
4. 程序会从 Cloudflare 官方地址下载安装包、校验 Cloudflare 数字签名、静默安装、连接，并重新测试三个网站。
5. 顶部显示绿色“GitHub、X、YouTube 均可访问”后，可以直接 `git clone https://github.com/...`，也可以点“网站访问”页右侧的链接在浏览器中打开 X / YouTube。

当前机器已经完成上述 WARP 配置，通常直接打开程序就能看到三个绿色状态。如果你在别的电脑上使用，程序同样可以自动安装并配置 WARP。

> 这是便携版程序，不需要额外安装 Python、Node.js 或运行库；系统自带的 .NET Framework 4.8 和 Git for Windows 即可。程序尚未做商业代码签名，Windows 首次运行可能显示“未知发布者”；请确认文件哈希后再运行。

## 网站访问

- **GitHub**：真实执行 `git ls-remote --exit-code https://github.com/octocat/Hello-World.git HEAD`，验证的是 Git 实际使用 HTTPS 的能力。
- **X（Twitter）**：真实 GET `https://x.com/`，记录 HTTP 状态和耗时。
- **YouTube**：真实 GET `https://www.youtube.com/`，记录 HTTP 状态和耗时。
- 顶部状态：三个全通为绿色，部分通为橙色，全部失败为红色。
- 该结果只说明网络是否能够到达这些站点，不代表具体内容、账号登录、年龄验证或地区版权权限一定可用。
- 网站状态检查可能会向目标站点发出普通 HTTPS 请求；程序不会登录账号，也不会上传任何本地文件。

> **关于本机代理模式**：它只设置 Git 的 `github.com` HTTPS 代理，浏览器访问 X / YouTube 不经过它。要全局访问三个网站，请用 WARP 或 WireGuard。

## 三种连接方式

### 1. Cloudflare WARP（推荐）

- 免费、无需注册账号；浏览器、Git HTTPS、SSH 等系统流量都会走 WARP 加密隧道，所以 X 和 YouTube 也一并生效。
- 下载源固定为 Cloudflare 官方：
  `https://downloads.cloudflareclient.com/v1/download/windows/ga`
- 安装前验证 Authenticode 数字签名，签名者必须为 Cloudflare, Inc.。
- 自动执行 WARP 注册、连接并重新检测三个网站。
- 如果网络环境限制 WARP，页面会明确显示“已连接但网站未通过验证”，可改用另外两种方式。
- 本机如果已有托管版 WARP，程序会尝试复用，不会主动更改组织策略。

### 2. WireGuard 配置

适合已经有 VPN 服务商提供的 WireGuard `.conf` 的用户。开启后是全局隧道，同样覆盖 GitHub、X、YouTube。

- 点击“选择 .conf 文件”导入；程序校验 `[Interface]`、`[Peer]`、`PrivateKey`、`Endpoint`、`AllowedIPs` 等字段。
- 只创建名为 `GitHubNetHelper` 的隧道服务，不会改动你已有的其他 WireGuard 隧道。
- 未安装官方客户端时，会先尝试 `winget`，失败后尝试 WireGuard 官方安装程序。
- 配置文件副本保存在 `%LOCALAPPDATA%\GitHubNetHelper\wireguard\GitHubNetHelper.conf`，目录权限收紧为当前用户、SYSTEM 和管理员。
- **程序不会显示或记录私钥。** WireGuard 本身要求把私钥写入配置，因此该文件是明文保存的，只是由 Windows 权限保护；请先确认来源可信。
- 导入新配置不会热切换正在运行的旧隧道：先“断开 WireGuard”，再“连接 WireGuard”。
- 本次交付没有真实 WireGuard 订阅配置，因而只完成了配置校验、隔离测试和界面检查，**未做真实 WireGuard 隧道连接验证**。

### 3. 本机代理（仅 Git HTTPS）

适合已经运行 Clash、v2rayN 等本地代理、且不想切换系统网络的用户。

```text
http://127.0.0.1:7890
socks5h://127.0.0.1:10808
```

- 程序使用该代理真实执行 `git ls-remote`，成功后才写入 Git 配置。
- 只设置 `http.https://github.com.proxy`，只影响 Git 对 `https://github.com` 的请求；不改系统全局代理。
- 写入前会加密备份原来的设置（Windows DPAPI，仅当前用户可解密）；点“恢复原设置”可还原。
- **不会让浏览器访问 X / YouTube 走这个代理**；SSH 连接也不受影响。需要整体访问这三个网站请用 WARP 或 WireGuard。
- 如果代理地址包含密码，Git 自己会把该代理写进全局 Git 配置；备份文件是加密的，但请勿使用不可信的代理。

## 命令行诊断

在当前目录打开终端，或者把完整路径写出来：

```powershell
E:\GitHubNetHelper\GitHubNetHelper.exe --diagnose --out E:\GitHubNetHelper\diagnose-now.txt
Get-Content E:\GitHubNetHelper\diagnose-now.txt -Encoding UTF8
```

诊断会分别输出 GitHub、X（Twitter）、YouTube 的测试结果，以及 WARP、WireGuard 和 Git 代理状态。  
`--diagnose` 在三个网站当前均可访问时返回 0，否则返回 3，方便脚本判断。

其他命令：

```text
--diagnose             只读诊断，不修改设置
--out <文件>           把诊断/自检结果保存为 UTF-8 文本
--self-test            运行内置测试（使用隔离的临时 Git 配置）
--download-warp <MSI>  下载官方 WARP 安装包并校验签名
--version              查看版本
--help                 查看帮助
```

如果本机 .NET 的 HTTPS 通道不可用，WARP 下载和网站检测会自动回退到本机已有的 Python 3（只用标准库），不影响安装包校验。没有 Python 时使用 Windows 自带 .NET HTTPS。

## 安全与边界

- 不修改 hosts、不安装新证书、不关闭防火墙或杀毒软件、不修改 DNS 服务器。
- 不打包第三方 VPN 节点或订阅凭据。程序只是配置本机已有的官方工具、自己的 WireGuard 配置或本机代理。
- 安装/连接 VPN 需要管理员权限：程序在需要时才请求 UAC，以管理员身份重新打开并自动继续刚才的操作；取消 UAC 不会修改设置。
- 操作日志会隐藏代理 URL 中的密码，也不会输出 WireGuard 私钥。
- WARP 和 WireGuard 的连接本身会改变系统路由/网络适配器，这是 VPN 的正常行为；点击“断开”即可撤销连接。
- WARP 由 Cloudflare 提供，受其服务条款和隐私政策约束；继续安装即表示你同意这些条款。
- 网站检测使用只读 HTTPS GET（GitHub 用只读 `git ls-remote`）；点击“打开”链接会在默认浏览器中访问对应网站。

## 验证记录

详细结果见 [验证记录.txt](验证记录.txt)。本次已实际完成：

- 编译通过（Windows 自带 C# 5 编译器，单个 EXE）。
- 内置自检 3/3 通过：代理地址规范化与脱敏、WireGuard 配置校验、Git 代理加密备份/恢复（隔离的临时 Git 配置）。
- 本机端到端：本程序自动下载并安装 WARP → 连接成功 → GitHub、X、YouTube 三项测试全部成功。
- 四个页面都通过界面渲染检查。

## 文件与重新构建

```text
GitHubNetHelper.exe       可直接运行的绿色版
使用说明.md              本说明
验证记录.txt              本次实测记录
SHA256SUMS.txt            文件哈希
docs/screenshots/         四个页面截图
```

工作区中的源码和构建脚本：

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1 -OutputDirectory 'E:\GitHubNetHelper'
```

`build.ps1` 会编译、执行内置自检、复制文档并生成 ZIP 包。界面可见区域为 920×708；在 100% 缩放的 Windows 10/11 上渲染正常。

发布“网站访问”功能后，程序标题改为 **网络访问助手**；可执行文件名仍保留 `GitHubNetHelper.exe`，以便旧快捷方式、命令行和配置文件继续使用。

## 常见问题

**点“安装并连接 WARP”后没反应？**  
请查看是否弹出了 UAC 或本程序的确认框。选择“是”后，原窗口会自动关闭，新的管理员窗口会接着操作。若点击了“否”，重新点击即可。

**WARP 显示已连接，但 GitHub / X / YouTube 还是打不开？**  
查看“网站访问”页具体是哪一项失败。若显示“已连接但网站未通过验证”，说明当前网络限制了 WARP 出口，请改用 WireGuard 或本机代理；如果几秒后恢复正常，点“重新检查”。

**打开 X 或 YouTube 后让我登录、验证或显示区域限制？**  
本程序只负责网络连通性，不处理账号登录、验证码、内容政策或版权地区限制。网络状态绿色只说明 HTTPS 请求能成功到达站点。

**以后怎么关闭或卸载？**  
关闭：打开程序 → WARP（推荐） → “断开 WARP”。卸载：Windows 设置 → 应用 → 已安装的应用 → Cloudflare One Client → 卸载。Git 代理可以在“本机代理”页“恢复原设置”。

**为什么网络状态需要管理员？**  
在 Windows 上 `warp-cli` 的状态接口只允许管理员读取。程序会用普通用户可读的 WARP 网络接口判断是否已连接；如果读取不到，就显示黄色/灰色状态并在下一次连接或断开时请求 UAC。

**程序会不会把我的数据发出去？**  
程序本体不运营任何服务器，也不上传日志、配置或私钥。网络访问只有：真实连接 GitHub / X / YouTube 做检测、从 Cloudflare/WireGuard 官方地址下载安装包，以及在你点击链接时用默认浏览器打开对应网站；WARP/WireGuard 的流量加密由对应客户端负责。
