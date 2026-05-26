# Shadowrocket TW Auto Config

一个面向 Shadowrocket 的分流配置文件。需要走代理的流量会统一进入 `PROXY` 分组，并自动从台湾节点中选择延迟最低的可用节点。

## 功能

- 使用 `url-test` 自动测试台湾节点延迟。
- `PROXY` 分组只筛选台湾相关节点名称，例如 `TW`、`TWN`、`Taiwan`、`Taipei`、`台湾`、`台灣`、`台北`。
- 常见国外服务规则统一指向 `PROXY`。
- 国内常见服务、局域网和 `GEOIP,CN` 规则保留直连。
- 不包含任何代理服务器账号、UUID、密码或订阅地址。

## 使用方法

1. 下载或复制 `lazy_group.conf`。
2. 在 Shadowrocket 中进入 `配置`。
3. 导入该配置文件。
4. 回到首页，对节点执行一次延迟或连通性测试。
5. 确认 `PROXY` 分组能匹配到你的台湾节点，例如 `TW-3`。

## 节点命名要求

该配置通过节点名称筛选台湾节点。你的节点名称需要包含以下任意关键词之一：

```text
🇹🇼
TW
TWN
Taiwan
Taipei
taiwan
台湾
台灣
台北
台中
新北
彰化
```

如果你的台湾节点使用其它命名方式，请修改 `lazy_group.conf` 中的 `PROXY` 和 `台湾节点` 两行的 `policy-regex-filter`。

## 配置入口

核心配置位于：

```ini
PROXY = url-test,url=http://www.gstatic.com/generate_204,interval=600,tolerance=0,timeout=5,select=0,policy-regex-filter=🇹🇼|TW|TWN|Taiwan|Taipei|taiwan|台湾|台灣|台北|台中|新北|彰化
```

`interval=600` 表示每 600 秒重新测速，`tolerance=0` 表示严格选择当前延迟最低的节点。

## 安全说明

本仓库只发布配置规则，不发布节点订阅、真实服务器地址、UUID、密码、Token 或其它凭据。导入前仍建议自行检查配置内容。

## 许可证

MIT
