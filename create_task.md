# 如何创建任务

## 基础任务
```JSON5
{
    "finish_cmd": ["kill @a"],
    "reward": ["minecraft:apple#4"],
    "hide": true,
    "lock": true,
    "id": 1
}
```
所有任务均代码以上 4 项，不可单独使用。

- `reward` 表示奖励。
- `finish_cmd` 表示完成后执行的指令。
- `hide` 表示任务是否默认隐藏。
- `lock` 表示任务是否默认锁定。
- `任务的 id` 任务的识别码，每一个 entry 中每一个任务均需不一样，默认为任务页数。

## 收集任务

```json5
{
    "type": "collect_task",
    "collect": {"tag:minecraft:planks": 3,"minecraft:apple": 10},
    "consume": false,
}
```

规则如上，使用页面类型 `collect_task`，`collect` 中写上需要提交的物品，`consume` 代表会不会消耗。

物品格式与 Patchouli 原生物品格式一致。

## 接近任务

### 接近坐标

```json5
{
    "type": "near_position_task",
    "x": 0,
    "y": 0,
    "z": 60,
    "range": 100,
}
```

你需要接近的位置的 x，y，z 坐标和需要接近的范围。