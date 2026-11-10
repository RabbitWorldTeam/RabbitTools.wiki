# 服务端设置

| 文件 | 用途 |
| --- | --- |
| `config/rabbittools-server.toml` | 建筑手杖数量、耐久、核心限制和撤销历史 |
| `<世界>/serverconfig/rabbittools-server.toml` | 可选的世界配置覆盖 |
| `config/rabbittools-client.toml` | 客户端显示和操作偏好 |

把对应手杖配置中的 `angel`、`destruction` 或 `exchange` 设为 0，可禁用该档手杖的相应核心。服务端配置由 NeoForge 同步给连接的客户端。

管理员可以按世界开关传送手杖，权限等级为 2。

```text
/rabbittools travelstaff status
/rabbittools travelstaff enable
/rabbittools travelstaff disable
```

RabbitTools 可独立安装。来自旧版 RabbitMine 的采矿锤和 `constructionwand:` 物品需要在升级前另行处理，当前版本没有自动映射。
