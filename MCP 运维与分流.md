# MCP 运维与分流

轻舟服务地址是 `https://你的面板域名/mcp`（Streamable HTTP）。到 **系统管理 → API / MCP Token** 创建独立令牌，按使用范围选权限。令牌明文只显示一次，保存在受信客户端配置或密码管理器中；不要贴到聊天、Issue 或日志。已泄露应吊销并重建。

## v0.5.7：查询分流规则

管理员需单独勾选 `mcp:routing:read`，原有令牌和预设不自动获权。

- `list_routing_policies`：查询全站分流规则、优先级、启用状态及版本。
- `preview_user_routing`：指定用户和订阅模式，预览每条分流规则是否生效。

这两项仅查看，不新增、修改或删除规则。手动变更请使用管理端 **网络与资源 → 分流规则**。调用记录可在系统管理查看；接口参数和许可见[仓库分流指南](https://github.com/mllt992/qing-zhou/blob/main/docs/mcp-routing.md)。
