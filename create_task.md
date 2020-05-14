# 如何创建任务

## 收集任务

```json
{
    "type": "collect_task",
    "collect": ["minecraft:stone#64"],
    "consume": true,
    "reward": ["minecraft:apple"]
}
```
规则如上，使用页面类型 `collect_task`，`collect` 中写上需要提交的物品，`consume` 代表会不会消耗，`reward` 表示奖励。

物品格式与 Patchouli 原生物品格式一致。