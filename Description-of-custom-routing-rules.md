## 自定义路由规则说明

一个数组，数组中每一项是一个规则；你也可以在路由规则中多选后导出到剪贴板后参考

```json
[
  {
    "port": "443",
    "network": "udp",
    "outboundTag": "block",
    "enabled": true,
    "remarks": "阻断udp443"
  },
  {
    "outboundTag": "proxy",
    "domain": [
      "geosite:google"
    ],
    "enabled": true,
    "remarks": "代理Google"
  },
  {
    "outboundTag": "direct",
    "ip": [
      "geoip:private"
    ],
    "enabled": true,
    "remarks": "绕过局域网IP"
  },
  {
    "outboundTag": "direct",
    "domain": [
      "geosite:private"
    ],
    "enabled": true,
    "remarks": "绕过局域网域名"
  },
  {
    "outboundTag": "direct",
    "ip": [
      "geoip:cn"
    ],
    "enabled": true,
    "remarks": "绕过中国IP"
  },
  {
    "outboundTag": "direct",
    "domain": [
      "geosite:cn"
    ],
    "enabled": true,
    "remarks": "绕过中国域名"
  }
]
```

### 详细说明请看 <https://xtls.github.io/config/routing.html#ruleobject>

### 例子 <https://raw.githubusercontent.com/2dust/v2rayCustomRoutingList/master/custom_routing_rules>