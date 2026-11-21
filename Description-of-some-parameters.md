## 未做界面设置的参数说明

### 前置说明

- 由于本 App 参数较多，一些并没有显示在界面上让用户设置，这个说明可以帮助用户了解和设置这些参数
- 位置：`v2rayN\guiConfigs\`

### guiConfigs 文件夹文件说明

- `guiNDB.db`：配置文件等大数据存储数据库，请不要修改
- `guiNConfig.json`：参数存储文件，json 格式，修改此文件时要先退出本 App，修改保存后再运行
- `pac.txt`：`Windows`系统代理脚本，可以修改，修改前请先 Google 文档格式
- `Mixin.yaml`：此文件是`mihomo`的 Mixin 文件，可以修改，前提是要理解文档格式 
- 其他以 GUID 为文件名的文件：这些是自定义配置文件，可以修改，请从 App 中打开编辑

### `guiNConfig.json` 文件说明

* 修改此文件时要先退出本 App，修改保存后再运行；App 界面上能设置的不会写
* `KcpItem`：Xray-core 参数，[文档说明](https://xtls.github.io/config/transports/mkcp.html)
* `GrpcItem`：Xray-core 参数，[文档说明](https://xtls.github.io/config/transports/grpc.html)
* `MainColumnItem`：App 界面参数，存储配置文件界面的列表属性
  - `Name`：列名称
  - `Width`：列宽度，设为`-1`则不显示
  - `Index`：顺序
* `Mux4RayItem`：Xray-core 参数，[文档说明](https://xtls.github.io/config/outbound.html#muxobject)
* `Mux4SboxItem`：sing-box-core 参数，[文档说明](https://sing-box.sagernet.org/zh/configuration/shared/multiplex/)
* `Fragment4RayItem`：Xray-core 参数，[文档说明](https://xtls.github.io/config/outbounds/freedom.html)
* `HappyEyeballs4RayItem`：Xray-core 参数，[文档说明](https://xtls.github.io/config/transports/sockopt.html#happyeyeballsobject)
* `GuiItem -> EnableLog`：本 App 的开启日志开关，默认是`true`，可改为 `false`
* `ClashUIItem -> EnableMixinContent`：是否启用 Clash 系 Mixin 功能，默认是 `false`，可改为 `true`
* `HysteriaItem -> HopInterval`：端口跳跃间隔，单位秒
* `SpeedTestItem -> SpeedTestPageSize`：测速分批测试时每批的服务器数量，默认是 `1000`
* `SpeedTestItem -> SpeedTestDelayInterval`：测速每批次之间的等待间隔，单位秒，默认是 `1`
* `UIItem-> HideColumnIpInfo`：是否隐藏 IP 信息列，默认是 `false`
