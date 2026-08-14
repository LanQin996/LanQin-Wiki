# CooPay 权限概览

## 基础权限

这些权限由插件声明为默认允许。

| 权限节点 | 描述 | 默认值 |
| --- | --- | --- |
| `coopay.trade.wx` | 使用微信支付创建订单 | `true` |
| `coopay.trade.zfb` | 使用支付宝创建订单 | `true` |
| `coopay.buy` | 购买礼包 | `true` |
| `coopay.info` | 查询订单 | `true` |
| `coopay.list` | 查询订单列表 | `true` |
| `coopay.cancel` | 取消当前订单 | `true` |
| `coopay.help` | 查看帮助 | `true` |
| `coopay.claim` | 领取已达到的累充档位奖励 | `true` |

::: warning 当前版本限制
`coopay.help` 已在 `plugin.yml` 中声明，但主命令直接显示帮助时没有执行该权限检查，因此当前版本无法通过此节点隐藏帮助内容。
:::

## 礼包额外权限

每个非默认礼包都可以在 `rewards.yml` 中配置独立权限：

```yaml
kits:
  example_1:
    permission: "coopay.kits.example_1"
```

玩家购买该礼包时，必须同时拥有 `coopay.buy` 和这里配置的权限。删除 `permission` 或将其留空，则只检查 `coopay.buy`。

## 管理权限

| 权限节点 | 描述 | 当前默认行为 |
| --- | --- | --- |
| `coopay.admin.totalpay` | 增加、减少或设置玩家累计充值金额 | OP 可用，普通玩家不可用 |
| `CooPay.admin` | 按累计充值为在线玩家补发奖励，并清空累计金额 | OP 可用，普通玩家不可用 |
| `CooPay.admin.reload` | 重载配置与数据库连接 | OP 可用，普通玩家不可用 |
| `CooPay.admin.performance` | 查看或重置性能统计 | OP 可用，普通玩家不可用 |

`coopay.admin.totalpay` 已在 `plugin.yml` 中声明为 `default: op`。其余三个管理权限没有显式声明，Bukkit/Paper 会按 OP 权限回退处理。生产服仍建议通过权限插件显式授予，避免把调账、补发和重载能力下放给普通玩家。
