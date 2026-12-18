# 后续路线：R7–R11（附平台收尾）

> 基线：`0.3.5` / `5ef0228`。下面的拆分来自原迁移计划与作者对 1.20.1 源码的结构盘点；旧计划的文件数曾被实测纠正，**所有数字只代表量级参考，不是验收清单或承诺**。动手前请重新核对目标版本实际依赖与当前分支，不要把准备做的内容写成“已完成”。

## 接手前先选一个能闭环的小目标

整体瓶颈在 R7：发射器载具与物理实体是后续制导、炮架和很多内容与 Mixin 的前置。但 R7 单体很大，第一次接手可以先做一件能独立说明、能验证的贡献，例如：

- 按 [TESTING.md](TESTING.md) 在真实客户端跑一组人工验收并留下可复现结果，尤其是 R6.7–R6.9 的装填/退壳与弹鼓存盘修复；
- 给现有但只靠手工验证的功能补清晰的实机证据或小型回归手段；
- 在能编译、能解释依赖闭包的前提下，从 R7b 的一个材质/方块族切入，随即补属性与自检；
- 相对独立的收尾项（部分 datagen、文档、客户端可隔离的注册整理）可以与 R7 并行，但不要为了“先交差”引入假实现或空壳注册。

每个 PR 尽量只做一个子轮或一个完整的小闭环，正文写清实际跑过的命令、观察到的日志/画面和仍待确认项。

## R7：发射器载具（最大的未完成块，已落 R7a）

目标是把现代多用途发射器/制导弹药发射器从方块、炮闩、载具控制到物理弹体与推进/制导整体迁完。原计划估计 41 文件，源码盘点实际约 **67 文件 / 6414 行**；依赖显著大于早期预期。

| 子轮 | 范围与起点 | 接手提示 |
| --- | --- | --- |
| **R7b** | `cannons/munitions_contraption_launcher` 炮体方块层：发射器主体、炮闩/快发炮闩、`cannon_end`、材质与方块实体，约 20 个源文件。大文件包括 `LauncherQuickFiringBreechBlock`（约 495 行）与 `MunitionsLauncherBlock`（约 420 行）。 | 先对齐 CBC 5.11.7 的炮闩、炮座和装填接口，再谈复用 1.20.1 代码。它 `import` munitions 侧类型，而 munitions 侧也依赖发射器接口，存在循环依赖；先迁被引用的接口/基础类型，保持每一步能编译。注册方块时要同步考虑方块实体、掉落物、语言、模型与渲染层。 |
| **R7c** | `cannon_control/contraption/MountedMunitionsLauncherContraption`，约 837 行。 | 连接炮体方块与炮座载具控制、装填、开火与数据持久化。可参考已完成的 `MountedMediumcannonContraption` / `MountedRotarycannonContraption` 的 1.21.1 写法，但它们是不同武器，不能直接套业务行为。应先确认依赖的 R7b/R7d 接口边界，否则容易成为无法实例化的大桩。 |
| **R7d** | `munitions/contraptions`：物理 contraption、实体、渲染与配置等，源码盘点约 7 个文件（含 3 个渲染、2 个配置）；核心 `MunitionsPhysicsContraptionEntity` 约 1067 行。 | 涉及 NBT/SynchedEntityData、实体移动与转向、载具碰撞/弹道、客户端插值渲染和专用服务端。把数据逻辑与客户端代码分开，注意 1.21.1 API 签名变化。服务端自检无法替代客户端物理观察。Sable 兼容要作为可选路径处理，不能绕过已有守卫。 |
| **R7e** | `munitions/munitions_contraption_launcher` 的 guidance / propulsion / fuel tanks 及属性处理器，约 20 个文件。 | R7a 已交付 `FuelType`、`PropelledContraptionMunitionBlock`、`MunitionsLauncherEnd`、`MunitionsLauncherBehavior`、三种配置 component 与材料属性骨架。剩余是红外/制导、推进、燃料箱方块/实体/交互及发射器弹体的业务接线；先以 R7a 已有类型为边界，避免再造一套平行属性系统。 |

**这一大轮的验收思路**：逐个子轮 `compileJava` 通过、注册/数据/资源自洽、新增数据逻辑有自检；最终需要真实客户端里装配、瞄准/发射、飞行/制导、命中与重进存档的完整验证。仅有编译通过或“类已存在”不算 R7 完成。

## R8：控制、瞄具与客户端内容

R8 不是单一功能，而是若干相互依赖的内容层；旧计划按 `cannon_control` 约 14 个、`content` 约 24 个文件估算，源码盘点时又有合并/调整，只能作规模参考。

- **紧凑炮架与控制**：`compact_mount` 相关方块/实体/配置与炮座交互，涉及 `MountedMunitionsLauncherContraption` 的接入。要与 R7c 的载具实现协调，别复制同一控制逻辑。
- **瞄具与相机**：sights 方块/实体、瞄准控制、相机、HUD/滚轮与相应输入处理。当前 `CBCModernWarfareClientCommon` 中按实体外观注册、相机 `CameraPossessionController.onClientTick`、烟雾渲染 tick 组织的调用等仍留为 `TODO(R8)` 注释或空操作；瞄具/相机回调仍是占位返回值。`index/CBCModernWarfarePackets` 尚未登记 R8 网络包，`network/RecoilingCannonUpdatePacket` 也未被接入。实现时要同时补注册、客户端/服务端边界、同步与测试。
- **烟雾排放器**：R6 已有弹药物品、投射物实体、引信/拆除配方和 JEI 展示；还缺排放器方块/实体、发射交互、效果与客户端表现。不要把“物品存在”写成“发射器已完成”。
- **渲染与客户端注册收尾**：实体 visualisers、烟雾/后坐等客户端表现、相关模型与资源。仅服务端通过的类不能证明客户端不崩；需要真正启动客户端检查日志和画面。

实现时继续维持客户端隔离：只在客户端环境加载的类不要被专用服务端提前解析。数据逻辑尽量在服务端可测；客户端部分单独做人工或真实客户端验证。

## R9：完整合成体系与生存获取

旧计划估算 crafting 体系约 22 个文件。当前 `crafting/` 已有铸造/未完成件及若干弹药装配配方类，`src/generated/resources/data/minecraft/recipe/` 有 9 份本模组生成的配方 JSON（含燃烧剂与烟雾弹）；缺口不只在“写几个 JSON”：

- 剩余配方类型、1.21.1 `RecipeSerializer` 的 `MapCodec` / `StreamCodec`、数据生成与序列化往返要补齐。
- 炮件/材料的生存获取链尚未闭合：完整方块成型/钻孔配方、所需材料与中间物品、相关缺件需要先梳理依赖。不要生成引用不存在物品的配方，也不要为了配方数量造无法使用的占位。
- 特殊 `CustomRecipe` 的 `isSpecial()` 会影响 JEI 与配方书是否显示；JEI 的展示条目与真实配方注册不是一回事，新增或迁移时要分别验证。部署器/机械手配方还走事件式查找，不能只靠数据 JSON 判断是否生效。
- 注意 1.21.1 数据包目录已从复数改为单数（如 `recipe/`、`loot_table/`、`tags/block/`），且 `runData` 会重写已提交的生成资源。

验收不能仅凭 `runData` 成功：应在生存/创造中核对配方可被正确发现、材料真实可得、产物与消耗正确，并观察 JEI/配方书是否如预期显示。

## R10：Mixin 与 Access Transformer

旧计划列过约 30 个 Mixin（相机及瞄具客户端注入、若干 accessor、其他业务注入）。当前 `src/main/resources/cbcmodernwarfare.mixins.json` 只登记 5 个通用 Mixin，`client` 为空；`META-INF/accesstransformer.cfg` 已有部分已启用的宽化项和待启用的注释清单。

- 先区分纯访问权限需求与真正需要改变行为/合成接口的需求：能稳妥用 Access Transformer 的优先评估 AT；需要 `@Inject`/`@Redirect`/接口合成等再上 Mixin，并核对 1.21.1 目标类签名与 `LocalPlayer`/相机差异。
- Mixin 配置按客户端/服务端分流，避免专用服务端加载相机等客户端类。每个 Mixin 都要有运行期证据：`instanceof` 合成接口、实际方法调用/行为断言或客户端日志，不能拿“compileJava 通过”或启动日志一句 `Mixing` 代替。
- 只声明 `implements` 却漏实现方法的 Mixin 能编译但会在运行期 `AbstractMethodError`。迁移时补齐实现并加断言；新增回归断言优于删除旧断言。

## R11：datagen 与 Ponder 收尾

- 当前 `datagen/` 只有 `CBCModernWarfareRecipeGen` 与 `datagen/assets/CBCModernWarfareBuilderTransformers`；方块状态、模型、语言、掉落物等由 Registrate/事件/已有生成器部分产出，仍有只写了一半的生成项以及标为 R11 的流体相关占位。需要把剩余数据统一迁进可复现的 datagen，逐次跑 `runData`、审阅 diff，并保证手动维护的父模型与贴图在生成前已存在。
- Ponder 依赖与版本已在构建脚本中，但仓库没有 Ponder 场景实现目录。等对应方块和交互真正迁移后再写能讲解实际行为的场景；不要先提交空场景声称“已完成 Ponder”。
- 以干净构建能重新生成必要资源、测试仍通过为准；生成文件与手工资源不要重复维护同一事实。

## 可选的平台残项收口（旧计划 R12）

项目已经是单 NeoForge 目标，但源码里仍可见 `forge/`、`multiloader/` 等历史命名与少量兼容/生成辅助类；同时 `IndexPlatform` 等还可能被未迁代码引用。原计划曾把这些列为 R12 清理项。清理前必须逐类检查引用链与真正平台职责，区分“历史命名但业务仍在用”和“已无用的多加载器残留”；**不要为了目录好看批量删除或重写**。这一步不是完成 R7–R11 的前置。

## 每轮的交付与记录

- 一次聚焦一个子轮/小闭环，保持能构建；新行为配数据断言，客户端/实机行为另列证据。
- 更新 [STATUS.md](STATUS.md) 的现状、[ROADMAP.md](ROADMAP.md) 的范围变化，以及 [TESTING.md](TESTING.md) 的验证结果；只记录实际观察到的事实。
- 版本号与发布节奏由接手维护者决定；纯文档改动不要顺手 bump 版本或改玩法。
