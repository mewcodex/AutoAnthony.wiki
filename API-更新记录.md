# API 更新记录

[English](API-Changelog) | [简体中文](API-更新记录)

本页记录面向模组作者的公开接口变化。以下文档和版本表适用于东尼算法 `0.3.190` 和游戏 `0.115.0`。

## 当前版本矩阵

每组公开接口独立维护版本。模组版本、API 版本和存档 schema 是三套不同的兼容编号。

| 命名空间 | API | 版本 | 职责 |
| --- | --- | ---: | --- |
| `ChaosCardGenerator` | `ComponentApi` | 3 | Profile、目录合并、出率和数值策略 |
| `ChaosCardGenerator` | `ComponentPackageApi` | 3 | 原子注册完整组件包 |
| `ChaosCardGenerator` | `ComponentLocalizationApi` | 2 | 绑定 RuntimeSpec 槽位的具名本地化模板 |
| `ChaosCardGenerator` | `ComponentValuationApi` | 1 | 自定义 opcode/variant 估值路由 |
| `ChaosCardGenerator` | `ComponentKeywordApi` | 1 | 稳定自定义关键词定义和生成规则 |
| `ChaosCardGenerator` | `CardTinkeringApi` | 6 | 按 Profile 读取面板、结构化持久化、估值、校验和重建 |
| `ChaosCardGenerator` | `NativeCardDecompositionApi` | 1 | 只读的人工审核原版卡组件目录 |
| `AutoAnthony` | `ExternalComponentCharacterApi` | 4 | 外部 Profile 身份、定义、运行期宿主和先古遗物桥接 |
| `AutoAnthony` | `ComponentPresentationApi` | 2 | 原子注册 HoverTip 路由 |
| `AutoAnthony` | `ComponentRuntimeApi` | 2 | 结构化 opcode 执行路由及数值槽读取 |
| `AutoAnthony` | `ComponentKeywordRuntimeApi` | 1 | 将自定义关键词投影到卡牌和提示 |
| `AutoAnthony` | `ComponentRunSettingsApi` | 2 | 本地及房主权威的生成设置 |
| `AutoAnthony` | `ComponentGenerationProgressApi` | 1 | 共用卡池生成进度界面 |
| `AutoAnthony` | `ComponentTriggerApi` | 1 | 安全分发玩家/卡牌触发器和读取实际 operation 数值 |
| `AutoAnthony` | `ComponentSurpriseApi` | 1 | 查询随机卡、已知状态和是否应隐藏 |
| `AutoAnthony` | `AutoAnthonySettingsApi` | 5 | 只读获取全部用户可见设置快照 |
| `AutoAnthony` | `AutoAnthonyEditorApi` | 2 | 外部编辑能力选择加入与单卡身份边界 |
| `AutoAnthony` | `AutoAnthonyFreeformCardApi` | 2 | 内置及带 Profile 的生成卡宿主创建 |
| `AutoAnthony` | `AutoAnthonyNativeCardApi` | 3 | 内置及可选的外部原版卡适配器 |
| `AutoAnthony` | `AutoAnthonyBalanceAdjustmentApi` | 1 | 实体卡采用平衡调整后卡池定义时的可选通知 |

`0.3.32` 还公开了 `CardNameGenerator.RegisterExternalParts`，用于原子注册经人工拆分的中英文卡名构词数据；
该入口没有单独的版本常量。

## 东尼算法 0.3.175–0.3.190

[迁移步骤与实测示例](115版适配) · [自 0.3.174 以来的源码变更](https://github.com/mewcodex/AutoAnthony/compare/6518a31...main)

20 个 API 版本常量和内置卡池快照 schema 10 均未改变。表中的两个命名空间都由 `AutoAnthony.dll` 提供。
请针对游戏 v0.115.0 重新编译，并检查以下变化。

- **0.3.190** 恢复恐惧、平稳韵律重做前的组件和触发关系。旧卡描述使用存档中的旋律子集、充能球种类和回手门槛。
  无界面运行时跳过进度遮罩。
- **0.3.188–0.3.189** 区分得力助手的耗能门槛和弃牌堆检查，以及如此甚好的累计技能牌次数。
  结算中的牌先完成打出去向，后续再按条件回手。参阅[运行时规则](运行时与提示)。
- **0.3.186–0.3.187** 设置迁移到 ModStorage，按游戏 v115 更新 30 套原卡配方。现有 514 个组件契约、
  660 条记录和 567 套可执行升级。保存时要保留末尾附加的选牌操作。能力按集齐旋律的事件编号计数，
  移除旧的 `ChaosCompositePower.FoolAllMelodiesTriggered`。
- **本阶段更早的更新** 增加 43 个多人专用模型，`ChaosCardRegistry.Count` 改为属性。
  `MultiplayerConstraint` 和 `CanBeGeneratedInCombat` 分别判断联机限制和战斗内生成资格。
  QuickSL 的读档传输独立于开局同步。常规随机牌中无需打出就能生效的部分单独计价。

[外部调用示例项目](https://github.com/mewcodex/AutoAnthony/tree/main/ApiContractSmoke)仅使用公开接口，
无需安装编辑器或角色框架。

## 东尼算法 0.3.174

- 运行时 API v2 新增 `ComponentRuntimeContext.TryGetValue` 和 `ComponentRuntimeApi.RegisteredPackages`。
  现有处理器的注册和执行签名保持兼容。
- 运行时和悬浮提示共用整包冲突检查与精确路由优先规则。模组仍应在启动时注册，各注册表在首次分派时锁定。
- 内置抽牌条件改为本次抽到至少一张技能牌即成立。组件 ID 与存档 schema 10 保持兼容。

## 东尼算法 0.3.166–0.3.170——114版适配

按游戏 `0.114.x` 核对。公开 API 版本和快照 schema 10 不变；使用方仍须针对当前游戏程序集重新编译。

- 原版目录为 660 条记录、515 个组件契约和 567 张可执行拆解牌，覆盖 85 张非多人愚者来源牌。
- 新增首次叽旋律、随机升级手牌、手牌变化为全力射击、悲伤变化为来源牌复制品、松脱全部箭矢等可组合组件。
- 更新原版数值与升级绑定，并显式区分和声护盾及刻薄的同值数值槽位。
- 读档保留已移除来源效果对应的六个旧愚者组件。
- 发射标签由实际发射组件推导，旧来源标签不会使其它效果牌错误变成发射牌。

详见[114版适配](114版适配)。

## 东尼算法 0.3.148–0.3.165——113版适配与愚者

当前按游戏 `0.113.x` 核对。API 版本矩阵和快照 schema 10 不变，但适配者仍须针对当前游戏和模组程序集重新编译。

- `GeneratedCharacter.Fool` 追加在 Colorless 后，已有枚举值不变。现在共七个内置目录：六角色加无色；按当前
  原版稀有度数量生成 606 张牌。不要写死愚者加入前的卡池数量。
- 原版目录包含 651 个类、659 条记录、517 个组件契约和 7 个关键词。566 张角色/无色牌可精确重建基础和升级
  效果；93 条特殊生命周期记录保持只读。愚者全部 84 张池内牌已覆盖。
- `GeneratedCardName` 新增可选 `MelodyTags`。构造函数和解构函数的二进制签名因此变化，直接构造或解构该记录
  的调用方必须重新编译；三参数源码调用仍然合法。不要从翻译后的卡名推断旋律标签。
- 射击 modifier、七种非空旋律子集、瞄准/拉伸/穿孔和永久成长都使用结构化契约；仍遵循既有的限制效果和
  主效果依赖规则。详见 [113版与愚者](113版与愚者)。
- 内置究极混沌从全部角色及无色目录取名；外部 Profile 保留自己注册的命名权限。先古词条出率参照稀有目录，
  但保留先古预算与先古卡图边界。
- 生成、升级和编辑器分析共用本卡减费的上下文封顶估值：累计预期减费不超过固定基础普通耗能；即时回费和
  蓝星另算。脱离整卡的原子价值不包含这层上下文。
- 多段伤害按原版绑定 `HitCount`/`CalculatedHits`，保留其它用途的 `Repeat`。显式 `NativeBindings` 的数值升级
  增量可以为 0，例如速行者只增加固有的升级。
- 113版的升级/降级及外部关键词生命周期按实例刷新缓存；选牌结果会在所属战斗结束后失效。原版拆解与编辑
  仍是独立可选功能，不是第三方角色接入东尼算法的前提。
- 冷启动读档直接恢复原本隐含为一张的变化效果的数量模板，无需先生成卡池预热文本注册表。复用原版本地化 ID
  前核对已保存的 opcode/variant，避免旧效果借用重做后的描述；退场词条保留存档执行支持。
- 源码包含最新原版数据、数值校准与专项测试。隔离环境完成八组开局/保存/续局，逐次检查七池；最终冷读档
  保留 606 张、重新生成 0 张。上述检查不等于双机联机实测。

## 东尼算法 0.3.105–0.3.147——生成拟合与生命周期保护

上表公开 API 版本和快照 schema 10 保持不变。以下属于实现与行为更新，不是新的注册契约。

- 多人开局由房主生成一次内置卡池，以有大小限制的可靠分块传输完整快照。客户端安装后确认游戏效果指纹，
  再进入原版开局流程。0.3.146 在房间构造阶段注册接收器、每次传输前重发引导消息，并加入有限重试和取消。
  详见[存档与联机](存档与联机)。
- 0.3.147 在随机卡原型生成可变实体时清除初始基础星费缓存；升级、临时减费和可变战斗复制仍保留原版行为。
- 全局 X 升级统一作用于所有合法 X 收益槽，排除费用和负面数值。结构化 `[[amount:scaled_x]]` 格式可正确表达
  3(X+2) = 3X+6 这类系数与加数，详见[运行时与提示](运行时与提示)。
- 专属增伤 modifier 和计数前缀只应用一次计数。估值和离散数值拟合计算完整触发次数，不把高次数收益压成单次。
  最终仍受整卡预算约束，因此高价值组件取较小系数本身不一定是错误。
- 即使没有旧式引用元数据，也会检查具名卡牌目标槽；组件内部自带的选牌流程无需再添加外部选牌器。
  编辑器保存前仍须使用严格 `Validate`。
- 初始牌修复把有限尝试分散到新牌壳；组件频率反馈缓存原版出率目标。防御预算、上下文消耗组合及先古卡池唯一性
  也做了进一步校准。这些调整影响新生成，不重写存档里已有的卡牌数值。
- 默认变化池遵守随机/原版卡池开关，即使来源是保留的原版初始牌；不会无差别替换显式变化候选或第三方卡池。
- 多人平衡性调整的显示不再依赖本机玩家先经过特定奖励钩子。延迟本卡减费作用于真正的战斗卡，不再误用触发代理。
- `tests/` 新增多项生成器和运行时专项回归，参阅[构建与诊断](构建与诊断)。

## 东尼算法 0.3.95–0.3.104——运行时、估值与组卡修复

上表中的接口版本保持不变，适配器无需重新注册组件包。

- “手牌为空”条件拒绝需要现有手牌的后续动作；“抽牌堆为空才能打出”拒绝依赖抽牌堆现有牌的选牌、变化、
  消耗、自动打出等动作。真正的抽牌仍然允许，因为它可触发洗牌。候选筛选和最终组卡均执行此限制，
  `CardEffectRules.HasValidEmptyPileConditions` 可用于单独检查。
- “本回合每获得过一颗蓝星”的预计次数由 **1.5** 改为 **3**，通用后续和旧式次数 modifier 共用此估值。
  估值调整影响新生成卡，不改写存档中的已有牌面数值。
- 动态计数前缀及其专属伤害次数 modifier 只消费一次计数，避免次数平方或退化为一次；抽牌增伤排除回合初始抽牌。
  滚石类成长正确关联其所属触发器。
- 衍生物变化按实际选牌数量执行；生成牌加入牌堆失败时仍保留错误日志。
- 平衡性调整刷新已经产生的奖励候选，避免在奖励中持久化原版无法序列化的筛选委托。读档恢复已完成战斗时，
  确认窗口准备好后先移除原生过渡黑幕，再等待输入，避免 LoadRun 与 FadeIn 互相等待。
- 描述高亮完整保留嵌套、多行 SmartFormat 表达式及空的 `{}` 占位符，修复君王之剑显示原始模板的问题，
  不替换原版动态变量。
- 启用初始牌替换时，随机基础牌可参与涡旋事件的附魔；原版其他附魔合法性限制保留。
- 详细嵌套动作观察与战斗结束计时改为按需启用，参阅[构建与诊断](构建与诊断)。

## 东尼算法 0.3.94——平衡性调整接入

- `AutoAnthonySettingsApi` v5 增加“两周（？）一次的平衡性调整”选项；不可变快照现包含全部 16 个玩家可见设置。
- `AutoAnthonyBalanceAdjustmentApi` v1 允许可选配套模组注册 definition 变化监听器。当未被单独编辑的实体牌
  采用平衡调整后的卡池定义时触发，配套模组可据此重建组件索引或容量，无需反射。
- 卡池调整会比较完整结构化定义；被 Card Tinkering 单独改过的牌不会仅因沿用同一卡槽 ID 而被覆盖。

## 东尼算法 0.3.70——按 Profile、可选的编辑接入

- `CardTinkeringApi` v6 按稳定 Profile ID 枚举组件与关键词，并公开不依赖本地化的
  `ComponentCategory` 元数据。
- `ExternalComponentCharacterApi` v4 可读取生成牌所属 Profile 和玩家当前活动 Profile。
- `AutoAnthonyEditorApi` v2 将外部编辑功能全部改为显式 capability；仅注册 AA 角色不会自动支持
  Card Tinkering。
- `AutoAnthonyFreeformCardApi` v2 可通过外部 Profile 注册的宿主创建预览、牌组卡和战斗卡，但必须由所属模组
  选择加入自由创建。
- `AutoAnthonyNativeCardApi` v3 支持可选的外部原版卡 adapter；注册后该 Profile 才选择加入原版卡拆解与
  自由创建。
- 自定义关键词定义可提供中英文显示名；编辑器面板会根据已解析 Profile 的关键词策略报告基础/添加/移除权限。

## 早期编辑接口重设计

- `AutoAnthonySettingsApi` v2 引入 `Current`；v4 将不可变快照扩充为 15 个用户可见设置；历史记录
  内部数据和生成临时覆盖仍不公开。
- `CardTinkeringApi` v5 以 `Analyze`、`AnalyzeAtX` 和聚焦查询替代拆散的 `Evaluate*` 方法。组件结果同时
  包含原子/上下文价值、触发频率、负面定价和资源返还。
- 配套编辑器不再反射私有平衡类，也不再补丁私有估值方法。
- 卡牌 payload schema 升至 2；临时开发期的旧 Card Tinkering payload 有意不兼容。
- `AutoAnthonyEditorApi` v1 提供确定性的身份重随机和随存档保存的显式应用入口；普通组件编辑仍不能改名或
  覆盖卡图。

## 东尼算法 0.3.42——结构化编辑与共享组合

- 发布 `CardTinkeringApi` v3：完整序列化结构化卡牌、读取生产环境整卡预算、校验组件组合，并重建描述和升级。
- 发布 `AutoAnthonySettingsApi` v1：配套编辑器无需反射即可遵守总开关和玩家的战斗外编辑偏好。
- 将语义相同的内置效果统一为共享 authoring 组件；角色前缀旧别名仍可读取受支持的旧快照。
- 普通下回合效果统一为触发器加通用结果；必须保存牌、目标、当前数值或未来选择流程的延迟事务保持原子化。
- 选中目标和敌人事件触发后的中毒统一使用 `T:Poison`，目标能力由 RuntimeSpec 结构表达。

本版不提升 `ComponentApi.ApiVersion`，因为注册和 profile 契约仍为 v3。使用新编辑接口的模组必须分别检查
其版本常量，并要求东尼算法 `0.3.42` 或更新版本。

内置旧 Template 名仅是迁移输入，不应复制到新组件包；请按 RuntimeSpec schema 匹配共享效果，并使用当前
目录中的 authoring ID。

## 东尼算法 0.3.32——外部角色运行时接入

本版在不修改原四参数 `ExternalComponentCharacterRegistration` record 的前提下扩展组件 API v3。

- `ExternalComponentCharacterApi` 升至 v3；`RegisterRuntime` 将 ProfileId 绑定到固定卡槽类型、当前局判定和卡池。
- 卡牌打出后、读档或重连后，持续能力可以重建外部角色的具体卡牌模型并正确触发。
- `GetActiveCardPools` 让色彩哲学家等原版跨卡池效果直接取得活动外部随机卡池，不再反射东尼算法私有方法。
- `ComponentRunSettingsApi` 提供完整本地设置，并可读取联机房主权威设置载体。
- `ComponentGenerationProgressApi` 开放与内置卡池相同的生成进度界面。
- `ComponentTriggerApi` 开放带递归保护、X/依赖值处理和清理逻辑的玩家/卡牌触发器分发。
- `ComponentSurpriseApi` 开放随机卡、已见过和惊喜模式隐藏状态查询。
- `CardNameGenerator.RegisterExternalParts` 取代对内部卡名表的反射修改。

只使用旧角色注册方式的 API v2 适配器仍保持二进制兼容。若要调用以上新接口，依赖项必须要求东尼算法
`0.3.32` 或更新版本；只检查 `ComponentApi.ApiVersion == 3` 不够，因为组件 API v3 早于这些增量接口发布。

### 从旧版外部适配器迁移

1. 保留已有的 `ExternalComponentCharacterRegistration` 调用。
2. 在角色注册之后、首次安装或读取定义之前，增加一个 `ExternalComponentCharacterRuntimeRegistration`。
3. 将对设置、生成进度、触发执行、惊喜模式和卡名表的反射改为以上公开接口。
4. 只由房主生成一次定义，同步完整有序列表，并让所有客户端安装同一份数据。
5. 继续由角色模组保存和同步自己的快照字段；东尼算法不会代替外部角色建立存档或网络字段。

## 东尼算法 0.3.10——组件 API v3

- 加入稳定自定义关键词 ID、Profile 独立的生成/升级权限和关键词运行时适配器。
- 加入 `ComponentSemanticFlags`，不再从 Template 名称或本地化文本猜测跨组件合法性。
- 加入直接绑定 `OperationRuntimeSpec` 数值/文本槽位的具名本地化模板。
- 组件包、提示和关键词包改为原子注册，并扩充注册前校验。
- 新快照改用结构化升级效果和本地化 ID；旧双语标签只作为迁移输入。
- 五个内置角色和无色池统一使用同一套人工审核结构化目录流程。

## 东尼算法 0.3.8——组件 API v2

- 加入保留原 recipe 出现次数的目录合并，并自动按源卡池权重贡献给究极混沌。
- 加入 Profile 独立的原版关键词及关键词升级权限。
- 加入古老牙齿、尘封魔典使用的可选外部先古遗物适配器。
- 外部 Profile 身份与借用的内置平衡原型正式分离。

## 东尼算法 0.3.7——组件 API v1

首个公开版本建立了结构化组件目录、相互独立的出率/价值策略、自定义运行时和提示路由、组件重复性、
外部固定卡槽，以及当前局定义安装接口。

## 兼容检查清单

- 分别检查适配器实际调用的每个 API，不能只依赖一个总版本号。
- 在模组初始化阶段完成包和外部宿主注册；首次解析 Profile、安装定义或执行 operation 后，对应注册表会冻结。
- package、profile、opcode、variant 和槽位 ID 必须使用稳定 ASCII；不得从本地化文本推断逻辑。
- 存档 schema 与 API 版本分开处理。当前快照是 schema 10；进行中的 schema 5-9 存档逐卡迁移，schema 1-4
  只保证历史记录可读。
- 保留受支持存档所需的旧结构化执行路由；联机时同步房主定义，不允许客户端各自重新生成。

当前签名见 [API 参考](API-参考)，完整角色接入流程见 [外部角色接入](外部角色接入)。
