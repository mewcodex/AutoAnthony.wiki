# 组件 API 概览

[English](Component-API-Overview) | [简体中文](组件-API-概览)

组件 API v3 把随机卡生成拆成几个互相独立的职责：

| 层次 | 主要类型 | 作用 |
| --- | --- | --- |
| 生成 | `ComponentGenerationProfile`、`IComponentCatalog` | 定义卡牌壳、组件、名称和策略 |
| 平衡 | `IComponentOccurrencePolicy`、`IComponentValuePolicy`、`IComponentValuation` | 控制出率、数值和最终价值 |
| 执行 | `ComponentRuntimeApi`、`IComponentRuntimeHandler` | 执行自定义结构化 opcode |
| 展示 | `ComponentPresentationApi`、`IComponentHoverTipProvider` | 为专属名词和引用牌添加提示 |
| 关键词 | `ComponentKeywordRuntimeApi`、`IComponentKeywordRuntimeAdapter` | 将稳定自定义关键词 ID 投影为游戏内关键词和提示 |
| 角色宿主 | `ExternalComponentCharacterApi`、`ExternalChaosCardModel` | 将固定 ModelDb 卡槽连接到本局定义 |
| 宿主服务 | `ComponentRunSettingsApi`、`ComponentGenerationProgressApi`、`ComponentTriggerApi`、`ComponentSurpriseApi` | 无需反射即可复用设置、进度、触发和隐藏逻辑 |
| 卡名 | `CardNameGenerator.RegisterExternalParts` | 注册经人工审核的同角色中英文构词数据 |

## 基本原则

- 实际逻辑只读取小写 ASCII ID 和 `OperationRuntimeSpec`，本地化描述只负责展示。
- 具名本地化模板直接绑定 RuntimeSpec 的数值/文本槽，不在渲染结果里匹配数字或词语。
- 组件出率、组件价值和数值随机互相独立。
- 所有注册都应在模组初始化时完成；开始生成或执行后注册表会冻结。
- `ProfileId` 才是外部角色身份；`GeneratedCharacter` 只是最接近的内置平衡/合法性原型。
- 外部模组仍负责自己的角色、卡池、卡牌类、衍生物、卡图、稀有度数量、存档时机和联机同步。

## 程序集和命名空间

引用 `AutoAnthony.dll` 以及通常使用的 STS2/Godot 程序集：

- 生成器接口位于 `ChaosCardGenerator`。
- 游戏运行时、提示和外部卡牌接口位于 `AutoAnthony`。

初始化时可检查版本：

```csharp
if (ComponentApi.ApiVersion != 3 || ComponentPackageApi.ApiVersion != 3
    || ComponentRuntimeApi.ApiVersion != 1 || ExternalComponentCharacterApi.ApiVersion != 3)
    throw new NotSupportedException("Unsupported AutoAnthony Component API version.");
```

以上只是核心接入路径的最低检查；适配器还应逐一检查自己实际调用的接口。完整矩阵见 [API 更新记录](API-更新记录)。
`0.3.32` 新增的服务也要求依赖该模组版本，不能只凭早已是 v3 的 `ComponentApi` 判断。

推荐注册顺序：组件包 → 可选卡名词片 → 运行时路由 → 可选提示 → 自定义关键词投影 → 外部角色 → 可选运行期宿主。新一局或读档时调用
`InstallDefinitions`，本局结束后调用 `ClearDefinitions`。
