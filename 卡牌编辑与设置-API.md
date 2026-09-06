# 卡牌编辑与设置 API

[English](Card-Tinkering-and-Settings-API) | [简体中文](卡牌编辑与设置-API)

本页面向检查或重新组合东尼算法卡牌的配套模组，只描述公开桥接接口。编辑器仍需自行负责界面、持久化、撤销
操作和联机传输。

要求东尼算法 `0.3.42` 或更新版本：

```csharp
if (CardTinkeringApi.ApiVersion != 3 || AutoAnthonySettingsApi.ApiVersion != 1)
    throw new NotSupportedException("Unsupported AutoAnthony card-editing API.");
```

## 基本规则

- 只操作 `GeneratedCard`、`GeneratorOperation` 和 `OperationRuntimeSpec`，不要解析渲染后的描述。
- 组件身份以 RuntimeSpec schema 为准；Template 文本只用于 authoring 和兼容。
- 默认使用数值平衡模式；仅在用户明确编辑激进模式卡牌时使用激进模式上界。
- 重建或安装前，必须校验完整的候选 operation 列表。
- 联机时只允许一个权威端生成结果并同步序列化数据，不允许各客户端分别重建。

## 读取玩家设置

```csharp
if (!AutoAnthonySettingsApi.Enabled || !AutoAnthonySettingsApi.AnytimeCardEditing)
    return;
```

该接口只读，只公开模组总开关和玩家是否允许战斗外编辑；不能更改设置，也不公开仅在下一局生效的选项。

## 读取价值

```csharp
CardTinkeringBudgetBreakdown budget = CardTinkeringApi.EvaluateBudget(card);

// 与数值平衡模式生成时使用同一个比较式。
bool aboveEnvelope = budget.NetValue > budget.OrdinaryUpperBound;
```

价值单位是普通单体伤害一点的百分之一。各字段含义：

- `PositiveValue`：考虑触发组合后的所有正面效果价值。
- `LinearCompensation`：从正面价值一侧扣除的线性负面补偿。
- `DownsideMultiplier`：强负面效果提供的容量倍率，最低为 `1`。
- `NetValue`：`(PositiveValue - LinearCompensation) / DownsideMultiplier`。
- `OrdinaryUpperBound`：对应费用、稀有度、类型、字段数和数值模式的生成上界。

`Evaluate(card)` 提供适合界面显示的简略结果。`EvaluateComponent(operation)` 不继承组件原先触发器给予的
折扣；把结果组件移动到新位置后，必须由新的触发链重新提供折扣。

## 校验与重建

```csharp
IReadOnlyList<GeneratorOperation> proposed = BuildProposedOperations();
CardTinkeringValidationResult validation = CardTinkeringApi.Validate(card, proposed);

if (!validation.IsValid)
{
    ShowErrors(validation.Errors);
    return;
}

GeneratedCard rebuilt = CardTinkeringApi.Rebuild(card, proposed, proposedUpgradeEffects);
```

校验覆盖触发器顺序和从属、目标来源、X 资源类型、能力牌专属组件、本卡移动、华丽收场/回手费用、数值减费
以及通用组合排斥。不要在运行时强行修补无效组合；应保留原牌或让玩家修改方案。

`Rebuild` 会保留卡牌壳本身的升级，把传入的组件升级应用到新列表，并从结构化本地化重新渲染中英文描述。
输入卡牌本身不会被修改。

## 保存或同步编辑结果

```csharp
string payload = CardTinkeringApi.SerializeCard(rebuilt);

// 将 payload 作为不透明的版本化字符串保存或发送。
GeneratedCard restored = CardTinkeringApi.DeserializeCard(payload);
```

该数据包含 RuntimeSpec、本地化元数据和升级数值槽位。其 schema 与 API 版本互相独立；不要手工改写 JSON，
应由 API 反序列化并拒绝不支持的 schema。

联机时必须由一个权威端完成编辑，再把同一个 payload 发给所有客户端并按相同顺序安装。东尼算法负责校验和
重建，但不会代替编辑器定义网络消息或存档字段。

## 触发器与原子组件

普通延迟/事件效果应由触发器连接同一个通用结果。例如目标中毒始终使用 `T:Poison`；兼容的敌人事件触发器
为它提供事件目标。

如果效果必须提前保存选中的牌、目标、当前数值或未来选择流程，就应保持原子组件。“按目标易伤层数获得力量”
同样保持原子化，因为易伤层数很高时力量的实际价值会递减。即使描述语法上能拆，也不能只移动其中一半。

完整接口见 [API 参考](API-参考)；更新已有适配器前请阅读 [API 更新记录](API-更新记录)。
