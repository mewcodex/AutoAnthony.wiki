# 卡牌编辑与设置 API

[English](Card-Tinkering-and-Settings-API) | [简体中文](卡牌编辑与设置-API)

本页面向检查或重新组合东尼算法卡牌的配套模组，只描述公开桥接接口。编辑器仍需自行负责界面、持久化、撤销
操作和联机传输。

东尼算法 0.3.190 对应 `CardTinkeringApi` v6、`AutoAnthonySettingsApi` v5 和 `AutoAnthonyEditorApi` v2。
版本字段是编译时常量。对于已注册的角色配置，启用编辑操作前应查询它实际支持的功能。

```csharp
if (!AutoAnthonyEditorApi.Supports(profileId, ExternalEditorCapabilities.GeneratedCardEditing))
    return;
```

## 基本规则

- 只操作 `GeneratedCard`、`GeneratorOperation` 和 `OperationRuntimeSpec`，不要解析渲染后的描述。
- 组件身份以 RuntimeSpec schema 为准；Template 文本只用于 authoring 和兼容。
- 默认使用数值平衡模式；仅在用户明确编辑激进模式卡牌时使用激进模式上界。
- 重建或安装前，必须校验完整的候选 operation 列表。
- 联机时只允许一个权威端生成结果并同步序列化数据，不允许各客户端分别重建。

## 读取 Profile 组件面板

内置和外部 Profile 都应使用 `CardTinkeringApi.GetComponentPrototypes(profileId)` 与
`GetKeywordPrototypes(profileId)`。返回项包含稳定 Profile ID、借用的平衡原型、结构化 operation、引用要求和
`ComponentCategory`；编辑器不得从本地化文本猜测类别。外部角色可以只支持东尼算法而完全不支持编辑器，
因此展示创造、身份重随机或原版卡拆解功能前必须调用 `AutoAnthonyEditorApi.Supports(...)`。

## 读取玩家设置

```csharp
AutoAnthonySettingsSnapshot settings = AutoAnthonySettingsApi.Current;
if (!settings.Enabled || !settings.AnytimeCardEditing)
    return;
```

该接口只读。`Current` 是一次不可变快照，包含全部 16 个用户可见选项：总开关、两种数值模式、平衡性调整、
究极混沌、替换初始牌、保留原版卡池、加入随机卡池（`AddGeneratedCards`）、原版描述拆解（`DecomposeOriginalCards`）、随机卡图、随时编辑、生成模式提示、内部 ID，以及三种惊喜模式。派生属性
`AnySurpriseMode` 和 `ActiveSurpriseMode` 可直接读取当前显示模式。

### v115 设置读取顺序

设置通过 `ModStorage.For("AutoAnthony")` 按游戏账户保存。首次加载时，如果新位置还没有设置，东尼算法会尝试
导入 `user://AutoAnthony/settings.json` 并保留原文件。后续优先读取 ModStorage。配套模组直接读取
`AutoAnthonySettingsApi.Current` 即可。

本局生成应使用 `ComponentRunSettingsApi.TryResolveMultiplayer(modifiers, out var settings)`。
有房主设置载体时返回 `true`，影响玩法的设置取自房主，惊喜模式显示仍取自本机。
没有载体时返回 `false`，输出为 `ComponentRunSettingsApi.Local`。
联机初始化时须先等待房主状态再生成或安装定义，详见[存档与联机](存档与联机)。

若配套模组缓存了由 operation 索引派生的单卡元数据，应注册一个
`AutoAnthonyBalanceAdjustmentApi.RegisterDefinitionChangedListener` 回调，并为回调提供的卡重建这些数据。
东尼算法不会把卡池级平衡调整覆盖到已被单独编辑的 definition 上。

## 读取价值

```csharp
CardTinkeringCardAnalysis analysis = CardTinkeringApi.Analyze(card);
CardTinkeringBudgetBreakdown budget = analysis.Budget;

bool aboveEnvelope = analysis.ExceedsOrdinaryUpperBound;
```

价值单位是普通单体伤害一点的百分之一。各字段含义：

- `PositiveValue`：考虑触发组合后的所有正面效果价值。
- `LinearCompensation`：从正面价值一侧扣除的线性负面补偿。
- `DownsideMultiplier`：强负面效果提供的容量倍率，最低为 `1`。
- `NetValue`：`(PositiveValue - LinearCompensation) / DownsideMultiplier`。
- `OrdinaryUpperBound`：对应费用、稀有度、类型、字段数和数值模式的生成上界。
- `EffectiveCost`：扣除预期普通能量/蓝星返还并应用统一费用曲线后的有效费用。
- `PositiveRewardFields`：整卡上界使用的独立正面收益类别数。

`analysis.Components` 同时给出 `AtomicValue` 和准确的 `ContextualValue`，并包含触发倍率、负面代价和预期
资源返还。脱离卡牌可用 `AnalyzeStandaloneComponent`；X 费牌用 `AnalyzeAtX(card, x)`。另有
`GetEffectiveCost`、`GetKeywordValue` 两个聚焦查询。公开估值路径不再依赖反射或复制的特殊组件名单。

`ExceedsOrdinaryUpperBound` 已包含接口的浮点容差。只通过此项无法保证随机生成时会接受这张牌。
生成器还会检查带被动效果的牌的主动价值占比及其他组合限制，详见
[估值模型](https://github.com/mewcodex/AutoAnthony/blob/main/BALANCE_MODEL.md)。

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

校验覆盖触发器顺序和从属、目标来源、X 资源类型、能力牌专属组件、本卡移动、选牌槽、华丽收场/回手费用、
数值减费和上下文依赖。仅在拖放中间状态可传 `CardTinkeringValidationOptions`，临时允许空触发器、孤立选牌器
或暂缺选牌器；保存/提交时必须使用默认严格校验。

即使缺少旧式引用元数据，`CardTargetSlot` 也是显式绑定：`thisCard` 指来源牌，其他具名槽必须对应选牌器。
内部自带选择流程的组件（例如选择生成的候选牌）无需第二个外部选牌器。不要从描述推断这些关系。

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

## 重随机单张生成牌的身份

普通组件编辑有意保持卡名和卡图不变。右键重随机身份必须显式使用 `AutoAnthonyEditorApi` v2：

```csharp
GeneratedCard rebuilt = CardTinkeringApi.Rebuild(liveCard.Generated, proposed);
AutoAnthonyEditorIdentity identity =
    AutoAnthonyEditorApi.RerollEditorIdentity(rebuilt, seed);
AutoAnthonyEditorApi.ApplyEditorDefinition(liveCard, rebuilt, identity);
```

`RerollEditorIdentity` 不会修改卡牌；相同的卡牌和 seed 会得到确定的结果。它复用正式生成器按组件、费用、
类型和卡色判断相关性的规则，按 Profile 的名称目录选择人工拆分词块，并保持“打击”和“形态”的特殊
后缀规则。普通内置模式使用当前角色名称，内置究极混沌使用全部角色和无色名称；外部 Profile 保留自己的命名
权限。普通牌排除尺寸不同的先古卡图；先古牌只使用所属角色自己的先古图。开启随机卡图时会保存来源和
变体 ID；读档或联机设备缺少对应卡图模组时，安全回退到同一原版来源卡图。

`ApplyEditorDefinition` 是唯一显式授权更换身份的接口。它允许修改名称和这一张牌的卡图，但仍拒绝改变普通
费用、蓝星费用、类型、目标、稀有度、角色、关键词或牌壳升级行为。身份和 definition 都随该牌存档。
直接调用 `ApplyTinkeredDefinition` 仍然拒绝身份变化。

外部 Profile 必须使用带 `profileId` 的重载。角色模组需要显式注册对应的
`ExternalEditorCapabilities`；普通的 `ExternalComponentCharacterApi.Register` / `RegisterRuntime` 不授予任何
编辑能力。`RegisterIdentityProvider` 会选择加入生成牌编辑和身份重随机；注册外部原版卡 adapter 会选择加入
原版卡拆解和自由创建。因此，只支持 AA 生成的第三方角色不需要支持或依赖 Card Tinkering。

## 触发器与原子组件

普通延迟/事件效果应由触发器连接同一个通用结果。例如目标中毒始终使用 `T:Poison`；兼容的敌人事件触发器
为它提供事件目标。

如果效果必须提前保存选中的牌、目标、当前数值或未来选择流程，就应保持原子组件。“按目标易伤层数获得力量”
同样保持原子化，因为易伤层数很高时力量的实际价值会递减。即使描述语法上能拆，也不能只移动其中一半。

完整接口见 [API 参考](API-参考)；更新已有适配器前请阅读 [API 更新记录](API-更新记录)。
