# CBCMW-NeoForge-1.21.1

CBC Modern Warfare 的 Minecraft **1.21.1 / NeoForge** 移植分支：把原先面向 1.20.1 Forge 的现代火炮附属迁移到 NeoForge 单平台。它建立在 [Create Big Cannons](https://github.com/rbasamoyai/CreateBigCannons)（下称 CBC）之上，内容涵盖中口径炮、转管炮、弹药装配、机炮弹药与弹鼓、燃烧剂、烟雾弹配方及反应装甲等。

> [!IMPORTANT]
> **维护状态：维护者目前暂停主动维护，没有继续推进的排期。** 这不是功能完整的正式发行版，也不应被视为仍在活跃开发的项目。欢迎社区补全、提交 Pull Request，或 fork 后继续维护；维护者不保证回复时限、PR 合并或后续发版。仓库的 Issues / Discussions 当前已启用。
>
> 想接着做，请先看 **[当前状态与功能清单](docs/public/STATUS.md)**、**[后续路线](docs/public/ROADMAP.md)** 和 **[测试记录与人工验收清单](docs/public/TESTING.md)**。给 AI 编程助手的工程约定单独放在 **[AGENTS.md](AGENTS.md)**。

本文档基线：版本 `0.3.5`，分支 `1.21.1-neoforge`，最近一次代码提交 `5ef0228`（2026-11-10）；公开交接文档整理于 2026-12-18。后续提交请以仓库历史为准。

## 现在已经有什么

- **中口径炮**：铸造铁、青铜、钢、下界钢四种材质，包含炮管、后坐炮管、炮闩、未完成铸件和物品形态；有可装配到炮座上的 `MountedMediumcannonContraption`。
- **转管炮**：青铜、钢、下界钢三种材质，包含炮管、炮闩、轴承与未完成铸件；`MountedRotarycannonContraption` 已接通装配、开火、后坐、退壳与弹药消耗链路。
- **大中口径弹药体系**：9 种中口径炮弹（AP、APDS、APFSDS、APHE、Canister、HE、HEF、HEAP、Smoke）各有整装弹与弹药筒形态；支持弹药筒组装、引信安装/拆除、曳光涂装，并通过 JEI 展示特殊装配配方。
- **机炮弹药与弹鼓**：HVAP、APDS、Canister、HE 四种机炮弹头；`incendiary_tip` 燃烧头；可存弹、存盘的弹鼓与容器界面，并包含机械手/部署器填弹所需的数据组件兼容路径。燃烧剂目前实现为命中后的小范围效果与点燃，不是飞行拖焰。
- **烟雾弹**：烟雾排放器弹物品、引信配方、拆除配方及投射物实体已登记；**烟雾排放器方块尚未迁移**，因此目前不是完整的可放置发射器功能。
- **其他内容**：反应装甲（ERA）的方块、楼梯与台阶，复合钢和碳钢的块、楼梯与台阶，重后坐弹簧，以及中口径炮与机炮相关实体、属性 JSON、音效资源。
- **接缝与兼容**：JEI 插件展示部分特殊配方；Sable 子维度载具兼容使用可选守卫，未安装 Sable 时不应被硬依赖拖垮；近期修复了弹鼓存盘崩溃、炮座/机械臂装填、退壳与部署器写数据组件等问题。

上面说的是“源码与资源里已经接通到什么程度”。哪些有自动自检、哪些仍缺实机通过记录，见 [TESTING.md](docs/public/TESTING.md)。R6.9 时 30 组服务器自检通过；这**不等于**所有玩法都已完成人工验收。

## 还不完整的地方

- R7 发射器载具只完成了 **R7a 基础件**；炮体方块层、载具 contraption、物理实体、制导/推进/燃料箱还没有形成可玩的完整链路。
- R8 的控制与内容层仍在途：瞄具/相机、紧凑炮架、烟雾排放器方块、相关网络包与客户端渲染/输入仍缺。当前代码里保留了 R8 占位，部分客户端路径是空操作，不能视为已实现。
- R9 的完整合成体系未补齐。当前本模组生成的配方 JSON 主要对应中口径弹药装配/引信/曳光、燃烧剂及烟雾弹处理；不能假定所有炮件都能在生存模式正常取得。
- 剩余工作、子轮拆分与风险见 [ROADMAP.md](docs/public/ROADMAP.md)。

## 环境与版本

| 项目 | 当前配置 |
| --- | --- |
| 模组版本 / ID | `0.3.5` / `cbcmodernwarfare` |
| Minecraft | `1.21.1`（元数据约束 `[1.21.1]`） |
| Java | 21 |
| NeoForge | 开发用 `21.1.235`；元数据要求 `>= 21.1.235` |
| Create | 开发用 `6.0.10-280`；声明范围 `[6.0.7,6.1.0)` |
| Create Big Cannons | `5.11.7+mc.1.21.1`；声明范围 `[5.11.7,)` |
| Ritchie's Projectile Library | `2.1.2-mc.1.21.1-neoforge`；声明范围 `[2.1.2,)` |
| Sable（可选兼容） | 编译期参考 `2.0.6`，配套 companion `1.6.0`；无硬运行时依赖 |
| JEI（开发便利） | `19.27.0.340`，仅开发运行与 API 编译使用 |
| Gradle Wrapper | `9.2.1`；ModDevGradle `2.0.141` |

实际打包时的依赖声明由 `src/main/templates/META-INF/neoforge.mods.toml` 展开生成；编译工具链和依赖版本以 `gradle.properties`、`build.gradle` 为准。仅从源码编译不等于已经验证某个游戏整合包组合。

## 构建

需要 JDK 21，并确保 `JAVA_HOME` 指向它。首次构建需要能访问 Gradle 发行包、NeoForge、Create、Registrate、JEI 等仓库。

```powershell
# Windows PowerShell / CMD
.\gradlew.bat compileJava
.\gradlew.bat build
```

在 Git Bash 或类 Unix 环境使用 `./gradlew compileJava`、`./gradlew build`。构建产物默认在 `build/libs/cbcmodernwarfare-<mod_version>.jar`（当前版本号为 `0.3.5`）。项目记录中最近一次 `compileJava` 已通过验收的记录是 R6.9 无错误；交接文档不代替你在当前环境中实际构建与验证。

### 本地依赖与 `libs/`

`libs/` 被忽略，仓库**不附带**第三方模组 jar。`build.gradle` 优先读取 `libs/` 下的同名 CBC、RPL、Sable 与 Sable Companion jar；缺失时 CBC、RPL、Sable 会尝试对应 Maven 回退。**Sable Companion 只显式读取 `libs/` 下的文件**，如果解析依赖时报告缺少 companion 类型，需要自行准备匹配版本的 jar 放进 `libs/`（或在本地构建配置中补充仓库），不要提交到仓库。不要用开发用的本地 jar 覆盖正式运行环境里已安装的模组版本。

### 开发运行与验收入口

```powershell
.\gradlew.bat runClient
.\gradlew.bat runData
.\gradlew.bat runServer -PserverPort=25567
```

- `runClient` 使用独立的 `run/` 目录。若 `run/saves/` 下已有存档，脚本默认自动进入排序第一个存档；加 `-PquickPlaySave=` 可关闭自动进入，加 `-PquickPlaySave=<存档目录名>` 可指定存档。开发目录里可能留有本地测试模组，不应挪到正式客户端。
- `runData` 使用 `run-data/`，输出到受版本管理的 `src/generated/resources/`。运行后会重写生成文件，请检查 diff，只提交有意的生成结果。
- `runServer` 使用 `run-server/`，默认端口 `25566`；冲突时用 `-PserverPort=<端口>` 覆盖，不要为此结束其他项目的进程。服务端运行目录与客户端隔离，避免客户端专用模组被服务端加载。
- 不要把裸 `runServer` 的 `BUILD SUCCESSFUL` 当成启动成功：模组加载失败时它也可能看似成功。应先从 `run-server/logs/latest.log` 确认 `Done (` 与 `[R5b-SELFTEST] PASS=... FAIL=0`，再在另一个终端运行 `.gradlew.bat serverAssertClean`；该任务检查致命标记、完成启动、自检是否执行及失败行。更完整的步骤和人工清单见 [TESTING.md](docs/public/TESTING.md)。

## 参与和接手

1. 读 [STATUS.md](docs/public/STATUS.md) 了解现有能力与边界，读 [ROADMAP.md](docs/public/ROADMAP.md) 选一块完整的小目标（R7 子轮或相互独立的收尾项）。
2. 让 AI 助手先读根目录 [AGENTS.md](AGENTS.md)；它记录了单平台迁移守则、源码地图、易踩的 API 陷阱和文档规则。
3. 做一项可独立解释的改动，运行 `compileJava`；有逻辑改动则补自检，有客户端/物理行为则按 [TESTING.md](docs/public/TESTING.md) 实机验证并记录结果。不要为了“全绿”删除断言或跳过检查。
4. 提交清晰的 PR 说明：范围、改动文件、实际执行过的命令/日志、已验证项、仍需人工确认项和已知风险。大迁移请按轮拆小 PR；不要顺手升级全部依赖或重写无关模块。

本仓库没有活跃维护者处理工单。Issues / Discussions 未启用时，可在 GitHub 上 fork 继续工作，或发起 Pull Request 说明问题与验证证据；是否合并、何时回复不作承诺。

## 来源、署名与许可

- 本仓库是 `yansunsky/CBCMW-NeoForge-1.21.1` 的 `1.21.1-neoforge` 分支，做的是原项目的 1.21.1 NeoForge 移植。元数据 `gradle.properties` 记载 `mod_authors=riftyboi`、`mod_group_id=riftyboi.cbcmodernwarfare`；它不代表本分支已获任何新的授权或背书。
- `gradle.properties` 的 `mod_license=MIT and CC BY-NC-SA (see github for details)` 是仓库现有的许可声明。仓库目前没有独立的 `LICENSE`、`COPYING` 或 `NOTICE` 文件，本文不自行补造完整条文；使用、再分发、商用或提交素材前，请向原作者与上游权利人核实具体适用范围。
- 元数据中的素材署名：Textures by RiftyBoi, BedrockBetter, Brownboy；Original CBC Textures by rbasamoyai, Milkyfur, LopyLuna。请保留署名，不要把上游素材改标为你自己的原创。
- Create、Create Big Cannons、Ritchie's Projectile Library、Sable、JEI、Registrate、Flywheel、Ponder 等是各自独立项目，遵循各自许可；仓库不包含它们的 jar 或反编译源码。

公开文档索引见 [docs/public/README.md](docs/public/README.md)。
