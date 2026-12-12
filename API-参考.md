# API 参考

[English](API-Reference) | [简体中文](API-参考)

## `ChaosCardGenerator` 命名空间

### `NativeCardDecompositionApi` v1

`Get(catalogId)` 按唯一目录键读取。`Resolve(nativeId, templateBindings)` 按原生 ID 和变体绑定查找，
原生 ID 不存在或缺少区分变体所需的绑定时返回空值。用 `ExecutionSupport` 判断能否编辑。保留
`TryCreateDefinition` 返回的完整定义。组件索引与升级绑定见[原版卡牌拆解](原版卡牌拆解)。

### 113版数据补充

`GeneratedCharacter.Fool` 追加在 Colorless 后。`GeneratedCardName` 增加第四个可选位置参数 `MelodyTags`，
直接构造或解构该记录的旧二进制须重新编译。`FoolMelodyNames.ApplyNameTags` 同步结构化旋律来源，
`FoolMelodySubset.WithMask` 选择非空子集，`FoolComponentRules.HasValidShootAssembly` 检查射击组合。
完整示例见 [113版与愚者](113版与愚者)。

`DerivativeSlotCatalog.RestoreSourceCountLocalization(operation, localized, spec)` 是为两类原本隐含一张的变化
效果恢复数量模板的显示迁移工具，不改变 RuntimeSpec 数值或玩法。内置快照在绑定衍生物前使用它；新自定义组件
应直接提供明确的数值槽和具名本地化，不依赖这条内置兼容路径。

- `ComponentProfileRequest`：用 ProfileId、平衡 Character 和 UnlockComponentRoles 标识一套生成配置。
- `ComponentGenerationProfile`：包含卡牌壳、组件、名称目录、出率策略工厂、数值策略和原版/自定义关键词权限策略。
- `ComponentPackageApi.Register`：先完整预检，再原子注册 profile、具名本地化、关键词定义与升级、唯一性和自定义估值。
- `ImmutableComponentCatalog`：从审核过的 `IroncladCardRecipe` 建立所有结构索引；历史类型名不限制角色。
- `ComponentApi.ComposeCatalog`：合并完整源卡池且保留用于究极混沌加权的原始出现次数。
- `IComponentOccurrencePolicy`：分别控制家族先验、接受率反馈、家族内变体，并只观察最终成品。
- `IComponentValuePolicy`：控制数值是否缩放、采样、限制、奖励和触发频率折算。
- `IComponentValuation`：以百分之一点普通单体伤害为单位评价最终结构化效果。
- `ComponentSemanticFlags`：声明正面、负面、限制、敌人伤害、能力构成、可缩放收益和本卡移动等跨组件语义。
- `ComponentLocalizationRegistration`：按 SemanticId 注册中英文具名模板；`[[damage]]`、`[[energy:energy]]`、
  `[[token]]` 等占位符直接绑定 RuntimeSpec 数值/文本槽。
- `ComponentKeywordApi`：注册稳定 ASCII 自定义关键词 ID 和可选的确定性合法性规则，不扩展游戏封闭枚举。

### `CardTinkeringApi` v6

- `SerializeCard` / `DeserializeCard`：完整往返卡牌、RuntimeSpec、具名本地化元数据和升级数值槽位。
- `Analyze(card, options)`：一次返回生成器实际使用的整卡预算，以及各 operation 的原子/上下文价值、
  触发倍率、负面代价和预期资源返还。
- `AnalyzeAtX`：按具体 X 支付值分析普通能量 X/蓝星 X 卡。
- `AnalyzeStandaloneComponent`：脱离卡牌上下文分析单个 operation。
- `GetEffectiveCost` / `GetKeywordValue`：读取有效费用和关键词价值。
- `Validate`：检查 X 资源、目标、触发器从属、选牌槽、上下文依赖、能力牌限制、本卡移动、减费和整卡组合规则；
  可通过 options 仅为拖放中间状态放宽完整性检查。
- `Rebuild`：只接受通过校验的组件列表，并重新生成双语描述和组件升级。
- `GetComponentPrototypes(profileId)` / `GetKeywordPrototypes(profileId)`：读取内置或外部 Profile 的实际组件与
  关键词面板，不把 Profile 身份压缩为 `GeneratedCharacter`。
- `CardTinkeringProfileComponentPrototype.Category`：供编辑器分组和着色的本地化无关组件类别。

`CardTinkeringEvaluationOptions` 默认使用数值平衡模式且不解析 X；只有明确分析激进模式卡牌时才关闭
`BalancedValues`。价值单位均为普通单体伤害一点的百分之一。

负面价值可以在 `ComponentValuationRegistration` 中选择一种方式：

- `NegativeLinearValuePerUnit > 0`：每单位线性补偿；
- `NegativeMultiplier > 1`：整卡倍率补偿。

两者不能同时设置。

`ComponentMultiplicity` 有三类：`Repeatable`、同卡至多一次的 `SinglePerCard`、同卡池至多一次的
`UniquePerPool`。卡池 unique 只在卡牌成功通过全部校验后占用。

## `AutoAnthony` 命名空间

### v115 内置卡牌

| 要查询的内容 | 公开成员 |
| --- | --- |
| 全部内置槽位数 | `ChaosCardRegistry.Count`，现为运行时属性 |
| 单个池的全部槽位，含多人 | `ChaosCardRegistry.TypesFor(pool)` |
| 单个池的常规布局大小 | `ChaosRunDefinitions.CountFor(pool)` |
| 模型所属卡池和槽位 | `ChaosCardRegistry.TryGetGeneratedCardSlot(card.Id, out var pool, out var slot)` |
| 是否仅限多人 | `card.MultiplayerConstraint == CardMultiplayerConstraint.MultiplayerOnly` |
| 模型是否允许战斗内随机生成 | `card.CanBeGeneratedInCombat` |

仍应保留游戏原生筛选。外部卡使用 `ExternalComponentCharacterApi.TryGetProfileId` 查询所属角色配置。
槽位表和示例见 [115版适配](115版适配)。

### 角色与运行时服务

- `ComponentRuntimeApi` v2 注册单个运行时路由或整包路由。`HasRoute`、`RegisteredRoutes` 和
  `RegisteredPackages` 可在注册锁定前查询。`ComponentRuntimeContext.TryGetValue` 按槽位 ID 读取结算数值。
- `ComponentPresentationApi.RegisterPackage`：原子注册自定义 opcode/variant 的额外 HoverTip。
- `ComponentKeywordRuntimeApi.RegisterPackage`：把自定义关键词 ID 投影为原版 CardKeyword、语义 tag、提示和升级回调。
- `ExternalComponentCharacterApi`：注册外部角色，安装、读取或清除本局定义。API v4 的 `RegisterRuntime`
  可选注册固定卡槽类型、本局活动状态和角色随机卡池，使持续能力和跨卡池事件无需补丁核心私有方法。
- `TryGetProfileId` 返回生成牌的稳定所属 Profile；`TryGetActiveProfile` 返回玩家当前活动 Profile。API v4
  还可为带 Profile 的自由创建构造已注册的外部固定卡槽宿主。
- `IExternalAncientRelicAdapter`：让古老牙齿和尘封魔典支持外部角色，无需本模组写死角色 ID。
- `ExternalChaosCardModel`：固定随机卡槽位的基类；外部模组只需覆盖 ProfileId、Slot 和 Pool。
- `ComponentRunSettingsApi`：读取本地设置，或从联机载体统一解析房主的完整生成设置。
- `ComponentGenerationProgressApi`：复用标准卡池生成/载入进度层。
- `ComponentTriggerApi`：通过正式路径触发角色专属事件，保留递归保护、X 值快照、依赖解析和选牌收尾。
- `ComponentSurpriseApi`：查询随机卡、已见状态和惊喜模式隐藏状态。
- `CardNameGenerator.RegisterExternalParts`：原子注册人工审核过的中英文卡名词片，无需反射私有字典。

### `AutoAnthonySettingsApi` v5

`Current` 返回不可变的 `AutoAnthonySettingsSnapshot`，覆盖全部 16 个用户可见设置，并派生
`AnySurpriseMode` 和 `ActiveSurpriseMode`。这里读取的是本机持久化选择；本局实际生成设置和联机房主设置
应使用 `ComponentRunSettingsApi`。该接口不能修改设置。ModStorage 的读取顺序见[卡牌编辑与设置 API](卡牌编辑与设置-API)。

### `AutoAnthonyBalanceAdjustmentApi` v1

`RegisterDefinitionChangedListener(listener)` 注册一个随进程存续的可选回调。未被单独编辑的实体牌采用平衡调整后
的卡池定义时，东尼算法会调用该回调；已有独立 definition 的卡不会被这次卡池同步覆盖。配套模组可用它清理
旧 operation 列表派生出的组件索引或容量，但不应修改无关卡牌，也不能假设 Card Tinkering 必然安装。

### `AutoAnthonyEditorApi` v2

- `RerollEditorIdentity(card, seed)` 按正式相关性规则确定性地选择同角色双语卡名和卡图身份，不修改卡牌。
- `ApplyEditorDefinition(card, definition, identity)` 是唯一允许更换单卡名称和卡图的显式入口；其它牌壳字段
  仍不可改变，结果通过 SavedProperty 保存。
- 普通牌排除先古图；先古牌仅使用所属角色的原版先古来源。可选卡图模组缺失时回退到稳定原版来源。
- 外部 Profile 默认不获得任何编辑能力。`RegisterExternalCapabilities` 可分别选择加入
  `GeneratedCardEditing`、`FreeformCardCreation`、`IdentityReroll`、`NativeCardDecomposition`；调用方用
  `Supports` 隐藏不支持的功能。
- `RegisterIdentityProvider` 及带 Profile 的重随机/应用重载由角色模组保留自己的名称、卡图与先古图规则。

### `AutoAnthonyFreeformCardApi` v2

带 Profile 的 `CreatePreview`、`CreateForDeck`、`CreateForCombat` 重载会使用外部角色注册的运行期宿主；外部
调用必须显式选择加入 `FreeformCardCreation`。

### `AutoAnthonyNativeCardApi` v3

`RegisterExternalAdapter` 可为一个 Profile 注册精确原版卡拆解适配器；它不是普通外部角色接入的必选项。之后
内置与外部定义可通过同一预览流程读取或物化，角色专属实例状态仍由 adapter 复制。

## 冻结与错误

组件 profile、估值和 multiplicity 在第一次 Resolve 时冻结；执行路由在第一次执行时冻结；展示路由在第一次
渲染提示时冻结；外部角色注册在第一次安装或读取定义时冻结。

非 ASCII ID、重复路由、缺少 RuntimeSpec/具名本地化、未知关键词、重复 semantic ID、错误 trigger owner、
空目录或与平衡原型不符都会在初始化阶段直接抛错。包注册会在修改注册表前完成预检，不会留下半注册状态。

游戏关键词枚举本身不可扩展。API v3 以 ASCII ID 保存自定义关键词身份，再通过运行时 adapter 投影；关键词
不是隐藏效果容器，其玩法仍必须有结构化 operation、运行时和估值路由。外部模组仍负责保存/房主同步完整定义、
具体卡牌类与卡图、自定义衍生物/充能球/状态解析和全新的卡牌生命周期钩子。
