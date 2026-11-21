## 常见问题

### 反馈问题时，开发者需要的日志从哪里找到？

反馈问题时应该在重现之前，先把原来的日志删除，重现后再把详细步骤和日志提交。
问题分为 v2rayN 问题 和 核心问题两种，所以日志也对应的有两种：

1. v2rayN 问题：比如界面操作，设置，测速，检查更新等，日志存放在 guiLogs 文件夹。
2. 核心问题：日志显示在主界面信息栏中，可以复制出来。

### 支持开启多个代理服务吗？

可以。发布中`zip`格式包为便携版，解压缩到文件夹后直接可以运行，存储文件位置为本文件夹；你可以复制多份拷贝后，并修改本地监听端口，同时运行后就可以开启多个代理服务。

### 在 32位操作系统下能使用吗？

理论上可以。但是从开发到测试都没有在 32 位操作系统下验证过，并且你需要自己编译。

### 在 Windows 7 / Win7 下能使用吗？

理论上可以。v2rayN 依赖 .NET 8 ，请看微软官方文档 https://learn.microsoft.com/zh-cn/dotnet/core/install/windows
相关的 issue 挺多的，搜索 https://github.com/2dust/v2rayN/issues?q=win7
因为 Golang 最新版本已经停止了支持 Win7 ，所以各个核心对 Win7 给出了特殊版本，需要你手动下载后放入 bin 文件夹中

1. Xray : 下载文件中包含有 win7 的包
2. sing-box : 下载文件中包含有 Windows legacy 的包
3. mihomo : 下载文件中包含有 Windows go120 的包

### 在 Windows arm64 下能使用吗？

理论上可以，但是 windows 对 arm64 的支持一直不好，所以并不能保证一定能用。
请参考 issue https://github.com/2dust/v2rayN/issues/7850  

1. [Windows 11 版本 24H2 支持的处理器 ](https://learn.microsoft.com/zh-cn/windows-hardware/design/minimum/supported/windows-11-24h2-supported-qualcomm-processors)
2. [Windows 11 版本 25H2 支持的处理器](https://learn.microsoft.com/zh-cn/windows-hardware/design/minimum/supported/windows-11-25h2-supported-qualcomm-processors)


### 为什么 Windows 自动配置系统代理模式下系统代理中只有HTTP代理而没有SOCKS代理

Windows 的系统代理正常只能配置HTTP代理，不支持SOCKS5代理但是支持SOCKS4代理。
参考讨论区： https://github.com/2dust/v2rayN/discussions/1553

### 在 macOS 系统上运行，开启自动配置系统代理，无法自动添加网络设置内的代理地址

v2rayN macOS 版本开启自动配置系统代理实际上是调用脚本实现的，所以可能是在你的设备环境下调用失败了，你可以查看日志来判断。脚本执行失败的日志可以在 guiLogs 文件夹中找。
解决办法可能需要你自己写个脚本来实现，参考 issue https://github.com/2dust/v2rayN/issues/6462

### 电脑翻墙后能否共享热点给其他设备

可以。在设置中开启允许来自局域网的连接，核对好端口号，设置好系统防火墙入站，然后在同局域网的其他设备上设置好代理参数。

### 怎么手动添加让steam下载走直连

https://github.com/2dust/v2rayN/issues/1361

### 使用v2rayN的一些体会供参考和利用debug日志自查自纠

https://github.com/2dust/v2rayN/discussions/5287

### PAC 模式和自动配置系统代理有什么区别？

* [系统代理和路由说明](Description-of-system-proxy-routing)
* https://github.com/2dust/v2rayN/discussions/3240

### 对DNS配置的增强的讨论

https://github.com/2dust/v2rayN/discussions/6457

### 为什么我在开启v2ray之后无法使用bing搜索

https://github.com/2dust/v2rayN/discussions/3489

### 点击“解除win10 UWP应用回环代理限制”出错

https://github.com/2dust/v2rayN/discussions/6097

### 关于更新 Windows WIN11 24H2 后代理失效的问题解决

https://github.com/2dust/v2rayN/discussions/5795

### 启用TUN模式问题的统一回复

TUN模式问题很复杂，直接看 issue 和 discussion

* https://github.com/2dust/v2rayN/issues/4539
* https://github.com/2dust/v2rayN/discussions/3888
* https://github.com/2dust/v2rayN/discussions/5828

### 在测试真连接时会显示运行 core 失败

信息框中显示运行 core 失败，一般是在延迟测试和测速中出现，有时候也会在启动活动配置文件出现。请把日志等级设置为 Debug ，然后把运行 core 失败时界面上显示的日志发出来。
提示内容大部分是因为配置错误或你的配置 Core 已经不支持了；或者就是本地监听端口已被其他应用占用，比如虚拟机。
相关的 issue 挺多的，搜索 https://github.com/2dust/v2rayN/issues?q=Hyper
如果自己解决不了，请统一反馈到 https://github.com/2dust/v2rayN/issues/6428

### 能代理游戏 或 加速游戏吗？

能代理游戏，但是不能加速游戏，并且可能需要你折腾路由等。建议购买专业游戏加速器使用。

### 托盘区显示的图标能自己改吗？

可以。在存储文件夹下，放入图标文件 NotifyIcon1.ico 到 NotifyIcon4.ico，就可以自定义托盘图标。会随着系统代理改变而改变。

### 在不关闭系统代理的情况下直接关机，重启系统后在不运行 v2rayN 时，系统代理是什么状态？

这种情况系统代理大概率是关闭的。因为 v2rayN 会接收系统的关机事件，然后会关闭系统代理。但是并不是一定会执行成功，因为系统可能等不到 v2rayN 执行完自己的事件就已经关机完成了。结论就是系统代理不一定是关闭的。

### 文件夹或路径中是否可以使用中文和空格等吗？

理论上是可以的。但是为了防止一些异常，还是尽量只用纯英文字符并移除空格等特殊字符。还有尽量不要放入有权限限制的目录中，比如 Windows 系统的 C 盘。

### 目前配置文件的生成流程

1. 首先生成入站、日志、路由、出站等基础配置。
2. DNS 配置分为两种情况：
    - 如果启用了 DNS 自定义配置，则会在自定义配置的基础上，添加 hosts、节点解析等内容到配置文件中。
    - 如果未启用 DNS 自定义配置，则会根据 DNS 基础设置和路由配置，自动生成 DNS 服务器及 DNS 规则分流相关配置。
3. 若启用了完整配置模板，则会将出站配置提取出来，添加到完整配置模板中，以上步骤生成的其他配置将全部被覆盖，不再使用。
4. 若使用了自定义出站，则会将对应出站直接替换为自定义出站配置。
5. 最终生成完整的配置文件。

简化流程图如下：

```mermaid
flowchart TD
    A[开始生成配置文件] --> B{是否启用完整配置模板？}
    B -- 是 --> C[仅生成覆盖出站配置，并应用到完整配置模板中]
    B -- 否 --> D[生成入站、日志、路由、出站等基础配置]
    D --> E{是否启用 DNS 自定义配置？}
    E -- 是 --> F[在自定义配置基础上，添加 hosts、节点解析等内容]
    E -- 否 --> G[根据 DNS 基础设置和路由配置，自动生成 DNS 服务器及规则分流相关配置]
    F --> H[继续生成其他配置]
    C --> I[完成配置文件生成，启动核心]
    G --> H
    H --> I
```
