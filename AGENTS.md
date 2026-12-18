# AGENTS.md：给接手维护的 AI 编程助手

> 这份文件写给在这个仓库里工作的 AI 编码助手，也写给想知道如何与 AI 协作的人类贡献者。根目录文件名沿用 Create 上游使用的 `AGENTS.md` 约定；下面的规则只针对本项目的 1.21.1 NeoForge 移植，不是 Create 的规则。

开始修改前请先读根目录 [README.md](README.md)，再按任务选读 [当前状态](docs/public/STATUS.md)、[剩余路线](docs/public/ROADMAP.md) 与 [测试记录](docs/public/TESTING.md)。基线是 `0.3.5`、分支 `1.21.1-neoforge`、`5ef0228`；分支和后续 git 历史优先于文档里的旧状态。维护者已暂停主动开发，不要假设有人及时 review 或回复。

## 1. 先定边界，再动手

- **只做用户要求且范围清楚的改动。** 大型迁移先选一个能独立解释、能编译、能验证的小闭环；一次修改同时换依赖、全仓格式化或顺手做多个子轮，会让接手者无法判断回归来自哪里。范围变大了先说明。
- **这是未完成的迁移分支，不是缺 README 的成品。** R7 只落了 R7a 基础件；R8 的紧凑炮架、瞄具/相机、烟雾排放器方块与客户端接线、R10 的客户端 Mixin、R11 的收尾仍在后面。不要把注册了物品、能编译或自检全绿说成玩法已完成。
- **先找事实，再信注释。** 计划、分析、TODO 可能过时。例如旧 TODO 可能还写某个已注册物品“未做”，而登记类里已经存在它；R8 的占位则会明确标着 `TODO(R8)`，代码确实没接通。接手时读调用点、注册代码、实际依赖签名与运行日志。
- **不要替用户做不可逆或对外动作。** 不擅自升级全部依赖、改 modifier/包名、重写历史、force push、发布版本或推送；提交/推送按当前用户的授权做。不要清理或回退不是你创建的工作区改动。

## 2. 构建、依赖与开发运行

环境以 `gradle.properties`、`build.gradle` 和 Gradle wrapper 为准，README 的版本表是当前快照：

- Java 工具链 **21**，Gradle wrapper **9.2.1**，ModDevGradle **2.0.141**；MC **1.21.1**、NeoForge **21.1.235**、Create **6.0.10-280**、CBC **5.11.7+mc.1.21.1**、RPL **2.1.2**。
- **Sable 是可选生态伙伴，不是硬前置**：编译参考 `2.0.6`，companion `1.6.0`，版本范围 `[2.0.0,)`。JEI 仅用于开发运行/API 编译（`19.27.0.340`）。
- `libs/` **被忽略且不应提交**，仓库不带第三方模组 jar。CBC、RPL、Sable 在本地文件缺失时有 Maven 回退；**Sable Companion 只有 `libs/` 的本地 `compileOnly` 路径，没有 Maven 回退**。首次接手先按 README 准备匹配版本的 jar；不要把私人本地 jar 或反编译源码加进仓库。

常用入口（PowerShell 用 `gradlew.bat`，其他 shell 可把 `./gradlew.bat` 换成 `./gradlew`）：

```powershell
.\gradlew.bat compileJava
.\gradlew.bat build
.\gradlew.bat runClient
.\gradlew.bat runData
.\gradlew.bat runServer -PserverPort=25567
.\gradlew.bat serverAssertClean
```

**运行目录已经隔离，别破坏这个前提：**

| 任务 | 目录 | 关键事实 |
| --- | --- | --- |
| `runClient` | `run/` | 若已有存档，默认 quickPlay 排序第一个；`-PquickPlaySave=` 关闭自动进入，`-PquickPlaySave=<目录名>` 指定。目录里可能有本地测试模组，不能把客户端专用模组放到服务端目录。 |
| `runServer` | `run-server/` | 默认端口 25566，可 `-PserverPort=<端口>`；常驻进程。端口被别的项目占用就换端口，**不要杀别人的进程**。 |
| `runData` | `run-data/` | 输出到受版本管理的 `src/generated/resources/`；会改写文件，跑完要审阅 diff。 |
| `gameTestServer` | `run-gametest/` | 命名空间配置为模组的 `cbcmodernwarfare`；现有主要回归不靠 GameTest。 |

构建成功和服务端启动成功是两回事：

- **`compileJava` 或 `build` 通过只说明编译/打包没报错。** 不证明 Mixin 生效、注册资源可用、客户端不断线或服务端启动完成。
- 服务端验收先在前台或后台启动 `runServer -PserverPort=25567`，从 `run-server/logs/latest.log` 看到完成启动（`Done (`、`For help, type "help"`）和 `[R5b-SELFTEST] PASS=<N> FAIL=0`，再在另一个终端运行 `serverAssertClean`。它**只检查现有日志**，不会自己启动服务器；裸 `runServer` 在模组加载失败时也可能报 BUILD SUCCESSFUL。
- `serverAssertClean` 查致命标记（`Mod loading has failed`、`invalid dist DEDICATED_SERVER`、`Failed to start the minecraft server`、`ModLoadingCrashException` 等）、完成启动、`[R5b-SELFTEST]` 是否存在及 `FAIL:`/`FAIL —` 行。确认你检查的是本轮最新的 `latest.log`，不要拿旧日志或此前 `BUILD SUCCESSFUL` 充当新证据。

更完整的复现步骤、自检覆盖与人工项见 [TESTING.md](docs/public/TESTING.md)。

## 3. 源码地图与当前接缝

Java 根包是 `src/main/java/riftyboi/cbcmodernwarfare/`（基线约 205 个 Java 文件）。资源分三层，提交前先弄清你改的是哪层：

| 位置 | 用途 |
| --- | --- |
| `src/main/java/...` | 模组源码。 |
| `src/main/resources/` | 手写资源、mixins/AT 配置、模板、数据包 JSON。 |
| `src/generated/resources/` | 受版本管理的数据生成结果，同时被 `sourceSets.main.resources` 加入 classpath；由 `runData` 重写，不应当随手编辑后又与生成器脱节。 |

主要包与职责：

- **根类**：`CBCModernWarfare`（注册/事件/自检入口）、`CBCModernWarfareClientCommon`（客户端回调）、`CBCModernWarfareTags`、`ModGroup`。
- **`index/`**：Registrate 登记与注册表入口。包含 `Blocks`、`Item`、`BlockEntities`、`EntityTypes`、`MenuTypes`、`Fluids`、`RecipeTypes`、`SoundEvents`、`Packet` 登记处、材料与属性 handler 登记等。找 ID、默认属性、注册事件优先从这里开始。
- **`cannons/`**：服务端炮体实现。`medium_cannon/`（底座、炮闩、后坐炮管、材质）、`rotarycannon/`（炮管/炮闩/轴承、材质）、`munitions_contraption_launcher/`（目前的 R7a `cannon_end` 与少量基础）。
- **`munitions/`**：投射物与弹药数据。`medium_cannon/` 下有 AP、APDS、APFSDS、APHE、Canister、HE、HEAP、HEF、Smoke 及配置；`autocannon/` 有 HVAP、APDS、Canister、HE、`ammo_drum/`；`smoke_discharger/` 当前只有弹药侧内容；`big_cannon/heap_shell/` 等也有共享爆炸逻辑。注意 `cannons/munitions_contraption_launcher` 与 `munitions/munitions_contraption_launcher/config` 是**两个不同包**，别混用。
- **`cannon_control/`**：炮座载具控制。`cannon_types/` 登记炮台类型，`contraption/` 已有 `MountedMediumcannonContraption`、`MountedRotarycannonContraption`、`RotarycannonSableCompat`；R7 的 `MountedMunitionsLauncherContraption` 尚未迁入。
- **`crafting/`**：`casting/`、`incomplete/`、`munition_assembly/`。后者负责弹药装配、引信/曳光等特殊配方；部分完整铸造成型/生存获取链属于 R9 未做完的部分。
- **`content/`**：目前主要有 `CBCModernWarfareTooltip` 与 `reactive/` 的 ERA。没有已接通的 `sights` 或 `smoke_discharger` 方块层。`compat/jei/` 是展示插件；`datagen/` 目前主要只有 `CBCModernWarfareRecipeGen` 与资源 builder transformers。
- **`mixin/` 与 `gametest/`**：Mixin 与 `MunitionAssemblySelfTest`。`mixins.json` 的 package 是 `riftyboi.cbcmodernwarfare.mixin`，当前只登记 5 个通用 Mixin（4 个机炮弹相关 + `CannonMountPointMixin`），`client` 为空。
- **`forge/`、`multiloader/`、`network/`**：有历史命名或尚待收尾的代码。单平台不等于这些目录都能删；`IndexPlatform` 还被一些未迁调用点使用。

### 现在确实是占位、不要误当作已实现

- `CBCModernWarfareClientCommon` 里实体外观注册、相机 tick、烟雾渲染 tick 仍被注释为 `TODO(R8)`；`onScrollMouse` / `onCameraSetup` 仅保留兼容签名和空操作，等 `AbstractSightEntity` 等迁入后再接通。对应的 `CameraPossessionController`、`SmokeDischargerBoxRenderer`、`AbstractSightEntity` 目前并不在 `src/main/java`。
- `index/CBCModernWarfarePackets` 仍为空；`network/RecoilingCannonUpdatePacket` 虽已有 codec 与处理代码，却没有登记到 `CBCRootNetwork`，目前不会真正收发。R8 还要补其余相机/瞄具/烟雾网络包，并注意客户端类不能在专用服务端类加载阶段被提前触碰。
- `IndexPlatform` 的瞄具假玩家方法仍会抛 `UnsupportedOperationException("TODO(R8): sight fake player is not ported yet")`；`index/Fluids` 等仍有 `TODO(R11)`。R7a 的 `FuelType`、几个属性 component 与接口只是基础件，不是可玩的发射器。
- **不要把占位改成假成功**（例如假实体、空数据生成一份看似存在的文件、让断言跳过失败路径）来声称完成。若必须保留临时占位，在 PR/提交说明与公开状态里明确写未实现范围；原工作流的 `docs/log/` 是本地记录，不随公开仓库发布。
- 源码注释可能引用 `docs/analysis/`、`docs/log/` 等本地私有记录（被忽略、不能公开）；公开克隆里没有这些文件。它们只能当线索，不能当可访问的需求或证据。

### 两个容易改坏的既有契约

- **弹鼓历史 ID 故意不一致**：方块注册 ID 是 `rotarycannon_ammo_drum`，方块实体与菜单是 `autocannon_ammo_drum`，来自 1.20.1。除非做有迁移方案的专门重构，不要“顺手统一”；自检会检查这个差异。
- **弹鼓不是普通弹药箱**：只有实现 CBC `AutocannonAmmoItem` 的弹药筒（如 `autocannon_cartridge`）可入鼓，整装弹头/`AutocannonRoundItem` 不是合法弹药。正确流程是先用 CBC 已装填药筒与弹头装配成弹药筒，再装鼓。`WorldlyContainer`/tag 之类不会自动改变准入判据。

## 4. 迁移与实现约定

### 4.1 业务语义基准和兼容边界

- **业务行为默认跟 1.20.1 源语义，接口形态跟 1.21.1 目标依赖。** 如果你持有更新的第三方 1.21.1 参考实现，它可能同时含 API 适配和新增玩法；新增玩法不能不加判断地搬来（例如发射器/机炮弹命中引信流程的行为应逐处比对 1.20.1，而不是看到新版本就照抄）。
- **生态兼容不是业务分叉。** 若前置模组自己就支持某个可选生态，我们应在不改变原有行为的前提下跟上适配。Sable、Create 的交互接口属于此类。判断拿不准时先列出分叉点与影响，再请用户决定。
- **基准材料不要入公开仓库。** 第三方 jar、反编译目录、旧源码快照、混淆映射里的第三方源码不属于这个项目可再分发的素材；只能作本地参考，不能把它们复制进提交。
- **实测范围可以推翻计划。** R7 计划曾写约 41 文件，结构盘点实际约 67 文件 / 6414 行；R6 收尾的 `MountedRotarycannonContraption` 曾被想当然列为“补两行”，实际是 537 行的一整轮。开工前先数文件和调用点，别按旧估时直接写空桩。

### 4.2 平台、客户端隔离与 Sable

- 目标只有 NeoForge 1.21.1，不要重新引入 Architectury/Forge 双平台壳或 `@ExpectPlatform`。保留的 `IndexPlatform` 只是给旧调用点过渡，不代表要继续扩平台层。
- 客户端代码必须用 `FMLEnvironment.dist` 判定并配合独立客户端类/事件类隔离；禁止让专用服务端加载相机、渲染、Screen、按键等类。不要使用已弃用（部分为 for removal）的 `@EventBusSubscriber(bus = MOD)` 旧写法。
- Sable 依赖必须是 `compileOnly`，绝不能用 `implementation`/`api` 把可选伙伴变成硬前置。调用形如 `if (CBCModsNeoForge.SABLE.isLoaded()) ...`，守卫为假时 Sable 类型不能被解析；优先用 CBC 的兼容门面（如位置变换/施力），不要自造反射桥接。
- 转管炮现有 Sable 逻辑里，位置从子维度投影到世界，但**方向不投影**（两个投影点相减会把载具位移混入方向）；速度继承沿用经过实测的缩放并保持可选守卫。改这段必须用装/不装 Sable 两条路径检查，不能只编译。

### 4.3 登记、模型与生成资源

- 注册优先沿用 `index/` 中的 Registrate 风格；`REGISTRATE.defaultCreativeTab(...)` 必须调用 `.register()` 才拿到可用的 `RegistryEntry`。新增方块/物品/实体、属性 JSON、语言、模型与数据组件要成套检查，不只看 Java 是否注册。
- **渲染类型用 `ModelBuilder#renderType("minecraft:cutout_mipped")` 等把 `render_type` 写入模型 JSON。** 不要用已弃用的 `BlockBuilder#addLayer`。NeoForge 预注册的 `minecraft:` 渲染类型名只有 solid/cutout/cutout_mipped/cutout_mipped_all/translucent/tripwire 这组内置项，自造命名空间名字可能不报错但渲染错误。
- **`runData` 的 `ExistingFileHelper` 会校验父模型存在。** `withExistingParent` 等引用到的手写父模型与贴图必须提前放在 `src/main/resources`；生成器结果在 `src/generated/resources`。父模型放错目录会在 datagen 直接抛 `IllegalStateException`。
- 1.21.1 数据包目录已单数化：`recipe/`、`loot_table/`、`tags/block/`（不是 1.20.1 的 `recipes/`、`loot_tables/` 等）。新标签用 `c:` 命名空间；`data/forge/` 是 NeoForge 的 legacy 警告来源，不要跟着旧快照新增。
- 改动生成器后跑 `runData` 并逐项审阅 `git diff -- src/generated/resources`；生成文件会重写，可能改动很多你不想动的资源。纯文档改动不需要跑 datagen。

### 4.4 数据组件、回合逻辑与自动化入口

- **物品自定义数据写 `DataComponents.CUSTOM_DATA`，不要写 `DataComponents.BLOCK_ENTITY_DATA`。** 后者有 NeoForge 的 `id` 校验，把 Ammo/Tracers 等自定义键塞进去后，物品一存盘/发包就抛 `IllegalStateException: Missing id for entity`。方块掉落带下来的合法 `BLOCK_ENTITY_DATA` 可以读，但写新值前要处理旧键，避免覆盖 GUI 里的新状态。
- 读弹鼓物品内容时兼顾 1.20.1 存档键与 CBC 1.21.1 组件：先读原有 `BLOCK_ENTITY_DATA` 的 `Ammo`/`Ammo1`/`Tracers`，缺失时回退 `CBCDataComponents.AMMO`/`TRACERS`；`Ammo1` 不可回退（会与主槽重复）。部署器/机械手填弹由 CBC 的 `AutocannonAmmoContainerFillingDeployerRecipe` 写 CBC 组件，不改回退读法就会静默读不到。
- 弹壳输出先写炮闩的 `outputBuffer`（物品 handler 槽 0），满了才生成掉落物或退回输入缓冲。1.20.1 的旧行为直接留在输入缓冲，不能因为“旧版如此”就把输出槽抽不到当正常。
- 自动化分两条路：装配到 `cannon_mount` 后由方块实体转发 contraption 的 `Capabilities.ItemHandler.ENTITY`，contraption 实现 `GetItemStorage` 才有可访问物品能力；未装配的方块实体要自己注册 `Capabilities.ItemHandler.BLOCK`。机械臂装填不是普通 ItemHandler 搜索，而走 Create 的 `ArmInteractionPoint` 与 CBC 的 `CannonMountPoint`；后者只认 CBC 自己的两种炮，因此自定义炮/发射器 contraption 必须处理已有 `CannonMountPointMixin` 的兼容路径（R6.9 的内联实现与旧 compact mount 行为有差异，扩展前先读代码）。
- 服务端数据逻辑与客户端表现分开验证：装填、存取、NBT 往返可以在服务端自检；实体渲染、相机/滚轮、粒子、音效、后坐观感、子维度位置与高速速度继承必须实机。

### 4.5 配方、JEI 与事件式扩展

- 1.21.1 自定义 `RecipeSerializer` 走 `MapCodec` + `StreamCodec`；配方的 id 由 `RecipeManager` 管理，不要再覆写已移除的 `Recipe#getId()`。数据生成目录是 `src/generated/resources/data/<namespace>/recipe/`。
- `CustomRecipe.isSpecial()` 恒真，所以原版配方书与 JEI 的普通分类不会展示它。工作台能用不代表屏幕上有条目；JEI 的可见组装页由插件用非特殊展示配方提供（如无形状展示 + lore），它们**不是**真实合成注册，不能把展示配方当可执行配方或反过来只加真实配方就宣称 JEI 完成。
- Create 机械手/部署器配方不是简单数据 JSON：由 `DeployerRecipeSearchEvent` 一类事件动态添加。只生成 JSON 或只测工作台无法证明机械手路径。当前生成数据有 9 份与中口径弹药、燃烧剂及烟雾弹相关的配方 JSON；R9 仍有材料与方块获取链缺口。
- JEI 专用语言键应放在不引用任何 JEI 类型的独立类里通过注册器写入；不要把 JEI 依赖带进服务端通用初始化。排查 JEI 是否加载时搜自己的 `cbcmodernwarfare` 插件日志，而不是只搜上游 CBC。

### 4.6 Mixin 与 Access Transformer

- 能用稳定的 AT 或普通 API 解决的不新增 Mixin；必须改变行为/合成接口时再 Mixin。新 Mixin 按其目标环境登记，客户端入口不要放通用 `mixins` 数组导致服务端加载失败。
- **编译通过不能证明 Mixin 生效。** 运行期用合成接口的 `instanceof`、真实方法调用或行为断言证明；日志里出现 `Mixing ... from cbcmodernwarfare` 只能作辅证。
- 如果 Mixin `implements` 了接口，Java 看不到目标类缺方法时也能编译，但运行时是 `AbstractMethodError`。逐个实现并添加运行期断言；布尔标记读写必须使用对称掩码（旧 `setIncendiary(false)` 用 `& ~1` 类错误导致永远清不掉，已在 `& ~3` 修复）。否则燃烧头拆不掉，且错误只在真实调用路径出现。
- AT 文件已有启用的条目，也留有注释待启用项；只启用你验证过的成员，不要整份全取消注释。当前 Mixin 配置 `defaultRequire: 1`，别用静默忽略失败的方式“让它过”。

### 4.7 常用 1.21.1 迁移断点

以下都是本项目碰过坑的点，改动前仍以实际依赖源码/字节码为准：

- `new ResourceLocation(...)` → `ResourceLocation.parse(...)`；`NbtUtils.readBlockPos(tag)` → `readBlockPos(tag, key)` 返回 `Optional<BlockPos>`。
- `ItemStack#save` 返回 `Tag`；需要 `CompoundTag` 用 `saveOptional(provider)`。`CustomData.update` 的 lambda 若调用返回非 void 的 `tag.put`，要用语句块体避免被推成 `Function` 而非 `Consumer`。
- `BlockState#getSoundType()` 无参版本已弃用，用 `state.getBlock().getSoundType(state, level, pos, entity)`。`Block#onProjectileHit` 现在是 protected 签名。
- `MenuType` 工厂多一个 `RegistryFriendlyByteBuf`；`SimpleValueContainer` 仅剩 `setValue(int)`，不要给不存在的 `getValue()` 加 `@Override`。
- `DirectionalBlock` 子类要实现 `codec()`，项目惯例是 `MapCodec.unit(this)`。实体/炮座 NBT 写入需要 `HolderLookup.Provider`；`BlockEntity#loadStatic`、contraption 的 `writeNBT`、CBC `CannonBehavior` 的 read/write 都比 1.20.1 多 provider。
- contraption 虚拟方块实体上的 `blockHolderGetter()` 可能是 null；`NbtUtils.readBlockState` 请从 `registries.lookupOrThrow(Registries.BLOCK)` 取查找器。`Contraption#toGlobalVector(Vec3, int)` 现为 float，调用时写 `0f`/`0.0f` 而不是整数 `0`。`ControlPitchContraption#onRecoil` 现为方向 + 位移 + `AbstractContraptionEntity`，位移参数不能省。
- Create 事件：`TickEvent.ClientTickEvent` 拆为 `Pre`/`Post`；鼠标滚轮 delta 拆 `getScrollDeltaX/Y`；`ComputeCameraAngles` 在 NeoForge 不可取消，只能设置 yaw/pitch/roll；`ItemDescription` 是 record，配色工具在 `net.createmod.catnip.lang.FontHelper`。
- CBC 根网络：`RootPacket` 没有 `rootEncode`，只留 `handle(Executor, PacketListener, Player)`；编码交 `CBCRootNetwork.PACKET_STREAM_CODEC`/registry-aware buffer。不要按 1.20.1 的 `ServerPlayer`/`FriendlyByteBuf` 签名重写。
- 需要新的 1.21.1 API 事实时，直接读依赖 jar 的类签名（例如 javap）或最小复现；不要凭 1.20.1 记忆补参数，也不要凭一个“看起来对”的方法名猜。

## 5. 验证与记录证据

1. **每次代码改动至少 `compileJava` 通过。** 不承诺零警告来掩盖新增警告，也不要因无关旧警告重写大块代码；记录实际的错误/警告与基线差别。
2. **改逻辑就加/改自检并运行服务端。** 入口是 `gametest/MunitionAssemblySelfTest.java`，由 `CBCModernWarfare` 在 `ServerStartedEvent` 调用并写 `[R5b-SELFTEST]` 日志。现有 30 组用 ①–㉚ 编号，新增断言延续编号并保留 `[R5b-SELFTEST]` 前缀与 PASS/FAIL 汇总格式，`serverAssertClean` 依赖它。不要在失败时删/跳过断言来换绿。
3. **选择真正能证明行为的手段。** 注册/数据往返/容器契约用自检；需要世界、方块交互或客户端渲染的另做真实客户端验证。NeoForge 21.1 的 `@GameTest` 纯逻辑测试也要求结构模板，没有模板直接崩不算测试通道；纯逻辑更适合并入 ServerStartedEvent 自检。Mixin 用运行期 `instanceof`/行为断言。
4. **实际启动看日志，别伪造结果。** 可写“本轮 `compileJava` 通过、旧 R6.9 日志记录 PASS=30”，不能把历史记录写成“我刚跑完全部通过”。未运行/仅静态检查/仅服务端验证分开写；相关证据来自由用户授权且可操作的运行环境。
5. **客户端与其他人工项按 [TESTING.md](docs/public/TESTING.md) 做。** 关键项包括 H01 启动资源、H04 音效、H08 弹鼓存盘幂等、H10 燃烧命中语义、H12 转管炮退壳、H14/H15 中口径炮自动装填/退壳、H16 Sable 可选双路径。新增 UI、实体、渲染或物理逻辑时在对应 PR 补具体操作步骤与期望结果。

## 6. 文档、提交与公开边界

- **公开跟踪的文档**：根目录 `README.md`、本文件 `AGENTS.md`、`docs/public/README.md`、`STATUS.md`、`ROADMAP.md`、`TESTING.md`。`.gitignore` 现在是 `docs/*` 加 `!docs/public/`：`docs/` 下除 `public/` 外的 HANDOFF、原始日志、计划、报告和参考材料仍被忽略。
- **不要 `git add -f` 本地私有文档、反编译参考、测试日志、`libs/`、`run*/`、`build/` 或临时文件。** 私有材料可能含本机路径、账号、私人邮箱、截图或第三方受限内容；公开文档只放经核实、脱敏、可以再分发的摘要。不要把本地原始报告整体拷进 `docs/public/`。
- 更新文档按职责：`STATUS.md` 写已接通什么和明确未完成什么；`ROADMAP.md` 写剩余范围与上手提示；`TESTING.md` 写实际验证记录、复现命令、人工步骤与边界；README 只保留稳定入口。新增长期 AI 约定写本文件。不要把“计划的目标”写成“已实现”。
- 文档统一使用简体中文，代码符号、ID、命令、路径保留原文并放在反引号里；相对链接在 GitHub 应可点。文档里的基线 commit 与日期是当时记录，改状态时一并更新；不要为纯文档改动顺手改 mod 版本、依赖版本或游戏逻辑。
- **提交信息用中文。** 迁移轮次沿用 `Phase 2 R<n>: <范围>`（正文写改动、修复、实际验证）；纯文档等提交用清楚的中文主题如 `Docs: ...`。不要把 `Initial commit`、`update files` 之类无信息英文主题当成本项目惯例。
- 提交前审阅 `git status`、`git diff`（包括 `.gitignore` 与实际新增文件）、`git diff --check`，只暂存有意文件。若跑过 `runData`/构建，把生成的意外改动与真正的资源变更分开检查，不盲目覆盖别人的工作。推送仅在任务明确要求时进行；网络偶发重置可以稍后重试，但不要改远端地址、强推或绕过鉴权。
- 许可与署名：`gradle.properties` 现有声明是 `MIT and CC BY-NC-SA (see github for details)`，仓库没有独立 `LICENSE`/`COPYING`/`NOTICE`。不要擅自选一个新许可证、抹掉作者署名或自称成果已获背书；引用上游模型/贴图/代码前先确认来源与权利。

## 7. 一份够用的最小交付清单

- 说明你选了哪个小范围目标、没有做什么；没有超出用户授权。
- 改动在对应包内，注册/资源/语言/数据组件成套；没有把 TODO(R8/R11) 当成已实现，也没有新增静默失败路径。
- 跑过 `compileJava`；有逻辑/注册改动则跑服务端自检与 `serverAssertClean` 并记录真实日志；客户端/物理行为明确列实机证据或“待人工验证”。
- 更新相关公开文档与验收步骤，提交信息为中文；提交范围只含有意文件，敏感/第三方参考未入暂存区。
