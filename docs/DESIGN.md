# DSH 视频生成插件 — 设计说明

> 这是 `dsh-video-forge` 的**设计决策记录**（中文），按时间顺序写下这个插件从立项到当前状态的每一次取舍、实测与踩过的坑。它不是 API 契约：实现变了这里跟着回写；§16、§17 里被推翻的方案原样保留，因为它们解释了现在的样子为什么是现在这样。
>
> **包名**：npm 上叫 `dsh-video-forge`。原占位名 `dsh-video-studio` 在 npm 上已被他人占用（`dsh-video-studio@0.4.3`，另一位作者，是一个仅 Windows、自装 ffmpeg 的本地剪辑工作台，功能面正好落在本文 §1 的非目标里）。
> **仓库**：`tkliuxing/dsh-video-forge`。**本地工作目录**仍是 `~/Code/github.com/tkliuxing/dsh-video-studio`——会话就跑在这个目录里，改名会连带改掉 hypatia 记忆的 scope，所以没动；本文提到本地路径的地方按旧目录名写。
>
> 面向使用者的文档是根目录的 [README.md](../README.md)（英文）与 [README.zh-CN.md](../README.zh-CN.md)；发版流程见 [RELEASING.md](./RELEASING.md)。§13 的验证纪律（绝不碰真实实例）是硬性规则，动手验证前先读它。
>
> **2026-10-15 规划讨论改变了方向**：插件以模型工具为主，整个视频工作流在工作区的对话里完成，工作区就是项目，工作台页面删除，工具收敛为 3 个，另配 5 个 skill。M3（2026-10-16 完成）之后，§3、§4、§5、§9 已回写为当前实现；§16 仍是目标设计，§17 是 M3 的计划与实施记录，§18 是 M4，§19 是 M5（右侧栏视频面板与文件查看器的 mp4 预览），§20 是 M6（对话栏的视频模型 chip），§21 是价格表远端化。


## 1. 目标与非目标

**目标**：给 DSH 一个"生成视频"的能力，**以模型工具为主**，用户只在**工作区的对话里**就能走完整个视频工作流（2026-10-15 修订，原为"既能被模型当工具调用，也能被人当工作台使用"）；**工作区就是视频项目**，剧本、分镜、素材、产物都在里面（§16.2）；**全部走在线模型**（Seedance / MiniMax / 各类中转站），用同一套协议表接入；生成过程不阻塞会话、不怕超时、重启后可恢复、**不会因为超时或重启付两次钱**；产物能在聊天窗口内直接播放；用户随时能在对话里问出花了多少钱（§16.5）。

**非目标（首期）**：

- **不接本地模型推理**（2026-10-13 撤销原 mlx-serve / MiniMax-H3 路线，见 P5）；本插件是**在线模型的客户端**，不做推理、不做权重管理。
- 不做视频剪辑/时间线/多段拼接（那是 `deepseek-ivideo` 的地盘；npm 上占用 `dsh-video-studio` 的也是这一类）。**本地 ffmpeg 已经存在，但只在教学路线里**：2026-11-20 起 `src/teach/ffmpeg.ts` 用 `node:child_process` 起 ffmpeg 做 CFR 编码、拼接、混音与时长探测。它没有变成可被调用的剪辑工具，`video_generate` 这条路仍然不拼接、不碰本地媒体，所以本条非目标仍然成立。§16.8 里「本地 ffmpeg 未决」那条已被这一步绕开，原文保留供对照。
- **不做按分镜批量生成**（2026-10-15）：一次生成一个镜头；分镜只是给模型参考的文本。
- 不做独立的工作台页面（2026-10-15，见 P8）。
- 不做**自动生成**的配音或字幕（让模型猜画面里说了什么）。教学路线里烧进画面的字幕是**作者写好的台词**（`storyboard.yaml` 的 `say`），2026-11-24 起由 `subtitles=` 滤镜烧入成片，见 `TEACH-VIDEO.md` §26；那是已知文本，不是生成物，与本条不冲突。

## 2. 已定决策

| 编号 | 决策 | 选择 | 依据 |
|---|---|---|---|
| P1 | 能力面 | **模型工具 + Web 面板一起做**；包结构一开始就按 Host+Client 双半区设计 | 用户决策；八个前例全部是双半区单包 |
| P2 | 后端范围 | **只做在线供应商**：首期 = `generic-openai-videos`（OpenAI 兼容 `/v1/videos`，覆盖中转站与 Sora 类通道）+ `ark-seedance`（火山方舟）；因此必须做协议表 | 用户决策（2026-10-13）；`dsh-newapi-video` 的教训是硬编码端点最先坏 |
| P3 | 产物与播放 | **落 `$DSH_HOME/dsh-video-forge/outputs`**，自建 token 化路由 + 工具卡片播放；另给显式"导出到工作区" | 内置 `/api/file` 20 MiB 上限、忽略 Range、无分段；attachment 音视频无专门处理；内置 `ui-chat` 无 video 节点 |
| P4 | 长任务 | **持久化台账 + `ctx.jobs` 承载"盯守"** | 用户决策；八个前例**没有一个**用 `ctx.jobs`，属新增设计原语，M0 必须验证 |
| P5 | 模型来源 | **只用在线模型，不接本地推理**。原 mlx-serve / MiniMax-H3 协议、`rgb8+pcm → MP4` 本地 mux 与 ffmpeg 依赖**整条撤销** | 用户决策（2026-10-13） |
| P6 | 验证环境 | **绝不使用正在运行的 dsh 实例**（`http://127.0.0.1:3080/`，即当前 GUI）；验证一律另起实例并显式指定独立 `DSH_HOME`、独立端口 | 用户决策（2026-10-13）；细节见 §13 |
| P7 | 定位 | **以模型工具为主**；整个工作流在工作区的对话里完成 | 用户决策（2026-10-15）；DSH 的对话总是开在某个工作区里 |
| P8 | 界面 | **删除"视频工坊"工作台页**（`main` + `sidebar.panellist`）；聊天卡片是唯一的工作界面，配置卡保留。**修订 P1** | 用户决策（2026-10-15）；见 §16.4 |
| P9 | 产物位置 | **产物落在工作区的 `renders/<shot>/vNNN.mp4`**，`video_export` 删除。**修订 P3**（台账仍在 `$DSH_HOME`） | 用户决策（2026-10-15）；见 §16.2 |
| P10 | 工作区组织 | **默认布局 + 清单映射**：`video-project.yaml` 可以把剧本、分镜、素材、产物映射到用户已有的目录 | 用户决策（2026-10-15），未选"固定预设"或"完全不规定" |
| P11 | 工具与 skill | **工具 3 个**（`video_generate` / `video_status` / `video_cancel`）+ **随插件附带 5 个 skill**（`video-project` / `video-prompting` / `video-storyboard` / `video-iterate` / `video-guide`） | 用户决策（2026-10-15）；DSH 的 `ctx.skills` 支持插件注册提供方；见 §16.3 |
| P12 | 成本可见性 | 台账保存供应商用量；金额 = 用量 × 价格表（**预设参考价，用户可改**）；事前估算**只在被问时**给 | 用户决策（2026-10-15）；两家接口都不返回金额；见 §16.5 |
| P13 | 下一阶段 | **先做真实通道验证（M2.5）**，用方舟 Seedance 与 MiniMax 的真实 key | 用户决策（2026-10-15）；三个协议至今只对 fixture 验证过 |
| P14 | 会话级模型选择 | **对话栏 chip**：`conversation.input.right` 上一个控件，为本会话选供应商/模型 + 时长/分辨率/画幅；优先级 **显式参数 > chip > 清单 `defaults` > 插件设置**；**本版包含参数菜单** | 用户决策（2026-10-20）；见 §20 |
| P15 | 价格来源 | **直接消费 LiteLLM 的 `model_prices_and_context_window.json`（raw GitHub 的 `main`）**，跟 main + 严格校验 + last-good 缓存；价格行加 `resolution`；离线用内置快照并标注 stale；汇率常数 7.0。**修订 P12 的"预设参考价"** | 用户决策（2026-10-21）；内置两行 2026-10-21 已核实偏低 2.5 倍/40%，见 §21 |

**默认项（本文直接定，不再讨论）**

- 超时后**只查不重提**：提供状态查询工具 + 工具描述与系统提示词双重约束，并在宿主层拦重复提交（前例中只有 `dsh-game-material-master` 做到宿主层）。**2026-10-15 发现的缺口**：现有实现先提交、后写台账，响应丢失时宿主层根本拦不住；改为"先写意图再提交"，见 §16.7。
- 凭据永不进模型上下文、不进浏览器：Config 用 `role('secret')`，UI 只回掩码。
- 文案全部走 locale 字典（硬编码会被 `verify-client-ui-i18n` 拒）。
- 产物**绝不自动删除**（对齐 DSH attachment 的既有价值观），只提供显式清理与容量提示。
- 声明 `dsh.engines.dsh` 与锁步 peer（前例八个里只有 iris 声明了 engines）。peer 区间必须写成 `^0.1.7-rc.1 || ^0.2.0-rc.1` 这种显式双段：因为门禁用 `includePrerelease: true`，单段 `^0.1.7-rc.1` 跨不到 `0.2.x`（这正是 issue #1 的成因）。

## 3. 包结构与清单

```
dsh-video-studio/               # 目录名；npm 包名 = dsh-video-forge
├── package.json
├── tsconfig.json
├── tsdown.config.ts            # Host 入口 + Client 入口双产物
├── vitest.config.ts            # 单测（排除在线测试）
├── vitest.live.config.ts       # 在线测试（`pnpm test:live`，有 key 才跑）
├── cordis.patch.yml            # 插入一行：id=video-forge, name=dsh-video-forge
├── icon.svg                    # 市场卡片图标，自包含 SVG，≤256 KiB
├── locale/en.json              # meta.title / meta.description
├── locale/zh.json
├── src/                        # Host 半区（函数插件）
│   ├── index.ts                # name / inject / Config / apply：组装运行时、注册工具与路由、开机对账、等宿主服务
│   ├── config.ts               # schemastery Config（volatile）+ snapshot() 取普通值
│   ├── settings.ts             # 纯类型 + 默认值 + 解析规则（无 DSH 依赖）
│   ├── provider-presets.ts     # 供应商预设目录（纯数据 + 校验）
│   ├── types.ts                # 台账、产物、请求的共享词汇
│   ├── ledger.ts               # 任务台账：先读后写、原子写、逐字段校验、进程内按文件共享
│   ├── operations.ts           # 生成 / 取消 / 列表 / 配置状态的唯一实现（工具与面板 API 共用）
│   ├── compose.ts              # from / characters / style：确定性地组装请求
│   ├── project.ts              # video-project.yaml 的读取与校验
│   ├── destination.ts          # 产物落点（提交前）与交付进工作区（下载后）
│   ├── session-context.ts      # 调用会话：id、工作区、权限档位
│   ├── workspace-fs.ts         # ctx.fs 的切片 + 测试用的本机实现
│   ├── materials.ts            # 素材解析（路径经 ctx.fs 读、文件头识别；URL 透传）
│   ├── watch.ts                # 盯守：轮询 → ctx.jobs 输出 → 下载 → 交付 → 结算
│   ├── reconcile.ts            # 开机对账、孤儿重试、用量补查
│   ├── notify.ts               # 接手任务结束后通知所属会话（M3.5）
│   ├── download.ts             # 拉取产物与尾帧到 $DSH_HOME（0600/0700 + 128-bit token）
│   ├── billing.ts              # 用量结算规则
│   ├── prices.ts               # 价格表：行结构/匹配/归一化上游价目（纯函数，无网络）
│   ├── price-source.ts         # 价格源：后台抓取/整份校验/缓存/退避/降级合成（§21）
│   ├── credentials.ts          # 凭据解析顺序（对象解构！）
│   ├── runtime.ts              # 运行时面，以及按台账文件共享的盯守表 / job 表
│   ├── providers/              # 协议表
│   │   ├── adapter.ts          # 协议接口 + HTTP/状态/错误归一化 + 审核分类
│   │   ├── dot-path.ts         # 可配置字段提取（中转站形状不可预知）
│   │   ├── index.ts            # adapterFor / cancelSupported / returnsLastFrame
│   │   ├── generic-openai-videos.ts  # OpenAI 兼容 /v1/videos（中转站、Sora 类）
│   │   ├── ark-seedance.ts     # 火山方舟 Seedance（含 return_last_frame）
│   │   └── minimax-video.ts    # MiniMax 海螺
│   ├── tools.ts                # 三个工具的 schema/文案/卡片元数据（薄适配层）
│   ├── trust.ts                # 面板 API 的信任门（回环 / 已配对设备）
│   ├── media-route.ts          # token 化媒体路由（GET/HEAD + Range/206，工作区文件的句柄校验）
│   ├── stream-route.ts         # 同源 Range 流路由（/api/video-forge/stream，M5；§9、§19）
│   └── panel-api.ts            # 面板 API /video-forge/api/{overview,cancel,selection}
├── src/client/                 # Client 半区
│   ├── index.ts                # 座位注册：toolview 卡片 / overlay badge / 配置卡；实时任务 store
│   ├── cards.tsx               # 工具卡片（生成卡片跟随实时状态）
│   ├── live-tasks.ts           # 按任务 id 的实时快照与引用计数轮询
│   ├── video-card-model.ts     # 卡片的纯推导（无 React）
│   ├── panel-api.ts            # 面板 API 的 HTTP 客户端（文档相对 URL）
│   ├── panel-data.ts           # 面板一次加载：overview + 扫 renders/（M5）
│   ├── video-panel-model.ts    # 面板的纯推导：合并、范围、分组、排序、两种播放 URL（M5）
│   ├── video-panel.tsx         # 「视频」面板（右侧栏 page tab，V3 手风琴，M5）
│   ├── video-preview.tsx       # 文件查看器的 mp4 渲染器（M5）
│   ├── badge.tsx               # shell.overlay 的进度 badge（无事时 return null）
│   ├── settings-card.tsx       # 配置卡
│   ├── providers-editor.tsx    # 供应商行编辑器
│   ├── config-card-seat.ts     # 主位 + 回退座位的选择策略
│   └── locales.ts              # 中英文字典
├── test/                       # 单测、契约测试、jsdom 卡片测试；live.test.ts 为在线测试
└── fixtures/                   # 离线仿真方舟 / MiniMax / OpenAI 兼容接口的假供应商（见 §13）
```

`package.json` 关键字段（对齐你现有插件约定与 `docs/user/develop/basic/publish.md`）：

```jsonc
{
  "name": "dsh-video-forge",
  "type": "module",
  "main": "lib/index.js",
  "exports": { ".": "./lib/index.js", "./client": "./lib/client.js",
               "./package.json": "./package.json", "./locale/*.json": "./locale/*.json" },
  "files": ["lib", "icon.svg", "locale/*.json", "cordis.patch.yml", "README.md"],
  "dsh": {
    "engines": { "dsh": ">=0.1.7-rc.1 || ^0.2.0-rc.1" },
    "bundle": { "patch": "./cordis.patch.yml" },
    "client": { "platform": "web", "inject": ["@deepseek-ai/dsh-client-runtime",
                "@deepseek-ai/dsh-client-locale", "@deepseek-ai/dsh-client-ui-conversation",
                "@deepseek-ai/dsh-client-ui-settings", "@deepseek-ai/dsh-client-ui-primitives"] }
  }
}
```

依赖规则（实测版）：与宿主共享实例的 dsh 包——`@deepseek-ai/dsh-tools`、`dsh-host-webserver`（**注意不是 `dsh-web-server`**）、`dsh-settings`、`dsh-credentials`、`dsh-jobs`、`dsh-system-prompt`——同时进 `peerDependencies` 与 `devDependencies`，区间写成 `^0.1.7-rc.1 || ^0.2.0-rc.1`。运行时依赖只有 `@deepseek-ai/schemastery`（配置 schema）和 `yaml`（读 `video-project.yaml`，无二次依赖，§17.5 决定）；**没有 zod、没有 mime-types**——MIME 与扩展名映射是自己写的几十行，少一个依赖。客户端半区只允许 `require` 平台模块表里的 9 个模块（`react`、`react/jsx-runtime`、`react-dom`、`react-dom/client`、`@deepseek-ai/dsh-cordis`、`dsh-client-store`、`dsh-client-ui-slots`、`dsh-client-ui-primitives`、`dsh-client-ui-dockkit`），其余一律内联，所以对 `ui-tool` / `ui-conversation` 只能做**类型导入**（编译期擦除）。**发布优先 npm 或 `pnpm pack` 的 tarball**，GitHub 直装需要用户 `allowBuilds` 授权（等于允许装包时执行代码），不作为首选分发路径。发版走 GitHub Actions + npm trusted publishing / OIDC，不在本地 `npm publish`。

## 4. 能力面 A：模型工具（3 个）

> 2026-10-16 起本节描述 M3 完成后的实现（规划见 §16.3，实施记录见 §17.6–§17.10）。判断与工作流将由随插件附带的 skill 指导（M4），工具本身只管宿主必须强制保证的事：花钱、密钥、去重、台账、盯守、产物写到哪里。**工具不依赖模型加载过 skill**：清单、风格、角色、产物位置都由工具自己处理，工具描述里写全了基本用法。

| 工具 | 参数要点 | 返回 | 说明 |
|---|---|---|---|
| `video_generate` | `prompt`（必）、`provider?`、`model?`、`mode?`（t2v/i2v/flf2v/s2v）、`first_frame?`、`last_frame?`、`reference_images[]?`、`duration_seconds?`、`resolution?`、`aspect_ratio?`、`shot?`、`from?`、`characters[]?`、`wait_seconds?`（默认 0） | `{ kind:'job'\|'done', task_id, provider, model, status, progress, job_id, artifact, message }` | 读清单 → 组装请求 → 定产物落点（拒绝在此发生，不花钱）→ 先写意图再提交 → `ctx.jobs` 盯守 → 立即返回；`wait_seconds>0` 时有界等待（上限 600 s） |
| `video_status` | `{ task_id?, limit? }` | 任务列表（状态、进度、产物位置 `location`、播放 URL、错误、审核标记、用量）；**不带 `task_id` 时另有 `setup`** | 超时、重启之后的唯一入口，"只查不重提"的落地机制。`setup` 给出：是否启用、默认供应商与模型、每个供应商的 key 状态（已设置 / 不需要 / 缺失及原因，从不给出值）、能否续拍、模型及其能力；当前工作区的清单状态、权限档位、`renders` 目录、已登记角色、是否设了风格 |
| `video_cancel` | `{ task_id }` | `{ cancelled, providerSupported, status, message }` | 请求供应商停止计费；与 `job_kill`（只停止盯守）语义不同。被接受的取消不会再发重启通知 |

`video_export` 已在 M3.3 删除（产物直接落在工作区）。客户端仍注册它的卡片，旧对话照常显示。

**请求怎么组装**（`src/compose.ts`、`src/operations.ts`，确定性，每次相同）：

1. 读工作区根目录的 `video-project.yaml`（经 `ctx.fs`；解析失败、节内未知键都在提交前拒绝）。
2. `from`：任务 id 或视频路径。来源必须是已成功、由方舟生成且记录了尾帧的 take；尾帧成为首帧（`i2v`，给了 `last_frame` 就是 `flf2v`），镜头沿用来源的。
3. `characters`：描述加进提示词；参考图（`refs`，文件名里可用 `*`/`?`，跳过隐藏文件，不分大小写）在 `s2v` 下发送，没指定模式又带参考图时自动用 `s2v`；与手动参考图合并去重后最多 9 张。
4. 清单的 `style` 加到每次提示词后面。台账 `params.prompt` 保留用户原话，`params.sentPrompt` 存实际发送的版本。
5. 清单的 `defaults` 补上请求没给的参数（供应商与模型成对使用）；参数不合法时，报错注明哪项来自清单。
6. 定产物落点（§9），然后才去读素材。

空提示词在拼接风格与角色之前就被拒绝。

**素材**：工作区相对路径或绝对路径（经 `ctx.fs` 读成 `data:` URL，上限 20 MB；扩展名不认识时看文件头识别 PNG/JPEG/GIF/WebP 与 MP4/MOV/WebM，所以拖进对话的无扩展名附件路径可以直接用），或 http(s) URL（透传）。有会话的调用拿不到 `ctx.fs` 时拒绝，不退回读本机。会话附件 id 不支持（§17.5 决定只做路径）。

**去重与审核**：指纹是规范化参数（实际发送的提示词、模式、几何参数、素材摘要）的 `sha256`，**不含 `shot`**——同样的输入换个镜头仍是同一次付费生成，也不能借换文件夹绕过审核拦截。去重窗口内同指纹拒绝并给出既有任务；输入侧被内容审核拒过的指纹永久拒绝（§16.7）。

契约遵循 `docs/cookbook/adding-a-tool.md`：`output.schema` 声明**一个**规范 JSON 值（每个对象都声明 `additionalProperties`），`output.render` 是给模型看的文案，`output.presentationMeta` 提供卡片所需的有界事实；`presentCall`/`presentResult` 是纯函数（回放也会运行）。`video_generate` 的 `isConcurrencySafe` 为 false（付费且占资源）。

## 5. 能力面 B：浏览器界面

> 2026-10-16 起本节描述 M3.4 之后的实现。**没有单独的工作台页**：视频只在对话里生成（§16.4），浏览器这一侧不能提交生成，也不写工作区文件。M6 起它有一处**自己的**写：对话栏 chip 的会话选择落到 `$DSH_HOME/dsh-video-forge/selections.json`（§20），仍然不碰工作区、不提交生成。

| slot | 用途 |
|---|---|
| `tool.call.toolview`（按工具名 keyed） | `video_generate` 卡片是主要工作界面：实时状态与进度、播放器、产物位置、视频被移走或删除时明确提示、排队或运行中可取消。`video_status`、`video_cancel` 与旧的 `video_export` 是紧凑行 |
| `shell.overlay`（badge） | 有任务在进行时显示数量，空闲时 `return null` |
| `plugins.bundle.config`（主）→ `settings.section`（回退） | 供应商与模型配置：从预设目录里挑（可加多个）、协议/默认供应商/默认模型都是选项、Base URL、Key（掩码显示 + 可写入）、模型能力矩阵（§8.1） |
| `sidebar.right.pane.tab`（M5） | 「视频」面板：右侧栏的 page tab，按镜头分组列出本工作区的成片、进行中与失败的片子，展开即播（§19） |
| `sidebar.right.tab.document`（M5） | 文件查看器的 mp4 渲染器：`renders/` 里的片子直接在同一个 tab 里播，工具栏仍是宿主那一套 |
| `conversation.input.right`（M6） | 「视频模型」chip：本会话的供应商/模型 + 时长/分辨率/画幅，点开是模型列表与参数菜单；未选就是"自动"，交给清单与设置（§20） |

**实时卡片**（`src/client/live-tasks.ts`、`src/client/cards.tsx`）：工具卡片拿到的数据在结果出来后就冻结了，所以生成卡片另从插件注入的 `liveTasks` 读取实时状态——注册时 `inject: () => ({ liveTasks })`（与 `ui-deliverables` 同一做法），卡片用 `useSyncExternalStore` 订阅。

- 同一任务 id 永远是同一个 source，按引用计数轮询 `GET /video-forge/api/overview?taskId=…`。
- 轮询节奏：第一张卡片订阅时问一次；生成中每 3 秒问一次；等宿主重试的任务（孤儿、结果未知）和出错后每 30 秒问一次；结束就停；最后一张卡片卸载也停。
- 面板 API 回答 403 或 404 时永久停止，卡片保持冻结时的结果。
- 取消时如果正好有查询在途，在它之后再查一次。
- 以台账为准，不依赖 job id（job id 重启后会复用）。

**视频面板的座位（M5）**：右侧栏 page tab，两段式注册（`ctx.sidebarRightTabs.register` + `sidebar.right.pane.tab` 用同一个 id）。理由与细节见 §19——关键点是浏览器没有"新建 tab"菜单（侧栏「+」写死打开引导页），所以零代码入口只有在 `guide[]` 里放胶囊，其余入口靠 `ctx.sidebarRight.openTab(kind)`。它是**只读**的：不提交生成、不写文件，所以不构成工作台的回归。

**三条座位选择的理由**（都在开发手册里踩过）：

1. **常驻面板不放浮层**。`shell.overlay` 的官方定位是 badge、toast、status pill，该层是 `pointer-events: none` + `> * { auto }`，铺满的 wrapper 会挡住整个应用。M2 的工作台放在 `main` + `sidebar.panellist`（同一个 id），M3.4 已删除。
2. **配置卡的家是 `plugins.bundle.config`**，以包名为 key 渲染在该 bundle 的详情页；没有插件管理页时回退到插件自己的设置页 `settings.section`（2026-12-14 改：dsh 0.3.0 删掉了 Settings → Plugins 那一页，`settings.plugins.tab` 这个座位随之消失，`dsh-client-ui-settings-plugins` 也不再发布；`settings.section` 两条线都有，由设置外壳声明）。两个座位同时注册会重复，所以 `config-card-seat.ts` 采用"先试主位 → 被拒则回退 → 主位晚到时迁移"（`register` 对未声明座位抛错，这个拒绝就是回退信号；`slots/changed` 在 `register`/dispose 内部同步触发，所以需要重入闩锁）。副产物：主位在时回退位不装，所以配置卡仍然只出现在一个地方。
3. **配置读写走 `ctx.configForms`**（经 `ctx.get('configForms')` 取，避免插件与宿主的 cordis 类型身份不一致），写用 `mutate([{ op:'set', path, value }])`：拒绝返回 `false`，传输失败才 reject。命名空间是 profile 行的 `id`（`video-forge`），所以要等 `whileServed(['video-forge'])` 成立再注册。

卡片只从 `ToolCallBlock` 的 args / content / meta 和注入的 `liveTasks` 派生，畸形输入回退为通用行。媒体播放走 §9 的自建路由。

**面板 API**：`/video-forge/api/{overview,cancel,selection}`。

- `overview`：不带参数时给配置卡和 badge 用（设置、供应商与凭据状态、任务列表、用量）；带 `taskId` 时只返回该任务的行和 `artifactState`（视频是否仍在写入时的位置），不查凭据。空 `taskId` 返回 400，未知任务返回 404，先等台账读完再回答。
- `cancel`：与 `video_cancel` 同一个函数。
- `selection`（M6）：chip 的读写。`GET` 回本会话的选择 + 模型能力矩阵 + 供应商凭据状态 + 插件的默认供应商/模型；`POST` 存一份选择（形状与取值校验，provider 与 model 必须成对）；`DELETE` 忘掉它。会话 id 必须给（`?session=`），缺了就是 400——chip 永远知道自己属于哪个会话，猜一个会把选择写进没选过的对话。
- `generate` 与 `export` 已删除。

> **信任门**：harness 只认证自己的 index 与 bundle，不拦插件路由，所以这一族自带闸门：本机回环放行，已配对设备放行（`remoteWebUiPairing` 在时），未配对的局域网浏览器 403；以 socket 地址为准，`X-Forwarded-For` 永不采信，并要求浏览器的同源标记。媒体路由用 128-bit token 授权，两者策略不同，理由都已写明。
>
> **密钥两条通道，职责不同**：**写**走官方的 `ctx.remote.credentials.{describe,set,unset}`（客户端 `inject` 需含 `'remote','remote.credentials'`），凭据域归宿主管；**读**（"已配置 / 来源 / `sk…1234`"）由本插件的 `overview` 计算，因为官方通道的任何读方法都不返回密钥值。密钥值只单向流动：进 password 输入框 → 送宿主 → 立刻从组件状态里丢掉，页面上永不回显，也不进日志。凭据行按配置里声明的 `authRef` 渲染，所以面板 API 不可达时——也就是最需要修 key 的时候——照样能设 key。

## 6. 长任务、恢复与取消

**台账**（`$DSH_HOME/dsh-video-forge/tasks.json`，原子写）：

```jsonc
{ "version": 1, "tasks": [{
  "localId": "v-20261013-0001", "provider": "ark", "protocol": "ark-seedance",
  "model": "doubao-seedance-1-0-pro", "providerTaskId": "…",
  "status": "submitting|unconfirmed|queued|running|succeeded|failed|cancelled|orphaned",
  "progress": 0.42, "submittedAt": "…", "updatedAt": "…",
  "paramsFingerprint": "<sha256>", "params": { /* 已脱敏 */ },
  "artifacts": [{ "path": "$DSH_HOME/…/v-….mp4", "bytes": 12345678,
                  "mime": "video/mp4", "width": 832, "height": 480,
                  "durationSec": 5.2, "token": "<128-bit>", "createdAt": "…" }],
  "error": null
}]}
```

**盯守**：`ctx.jobs.start({ kind:'video', label, owner, run })`，`owner` 是**会话 id**（`exec.agent.id`，不是 Agent 对象——文档 `adding-a-tool.md` 写的 `owner: exec.agent` 会在运行期抛错）。`run(job)` 拿到的是 **`JobHandle`**（`append` / `updateProgress`），不是 `ctx`。`run` 每 `pollIntervalMs`（默认 5000，按 provider 能力矩阵可调）查一次 provider，把进度按行推进 job 输出环（模型用 `job_output` 读，人在 Web 任务列表看），到终态结算并附产物摘要。工具发布 jobId 之后使用**任务自有的取消信号**，不再用 `exec.signal`（后者只影响本次调用的等待）。

> **M0 那个"无前例"的问号已经落地（2026-10-13 实测）**：`ctx.jobs` 确实能用，但有一个**作用域围栏**——`jobs-local` 的 `servesOwner()` 要求"从 owner 作用域可达的层里存在 controller"，而 `@deepseek-ai/dsh-tool-jobs` 的 controller 是**按 agent 作用域**挂载的。因此：
> - 从**工具的 execute** 里带 `owner: exec.agent.id` 启动 → 正常，`job_output` / 完成通知 / `job_kill` 全都按设计工作；
> - **无 owner 启动**（例如 `apply()` 里的重启对账，那时没有活着的 agent）→ 一律抛 `background jobs unavailable: no job controller serves this agent`。
>
> 结论：watch 的**轮询循环与驱动方式解耦**。同一循环有两个驱动——`startWatch()`（job，agent 作用域）与 `startInProcessWatch()`（定时器，无 agent 时用，进度只进日志与台账，`video_status` 是读取面）。这条也修正了一个真实缺陷：早先对账把"起不了 job"误判成"联系不上 provider"，把健康任务标成 `orphaned`——现在两者的失败路径严格分开。

**重启恢复**：`apply()` 读台账；`status ∈ {queued, running}` 的任务先查一次 provider 实际状态再决定：还在跑就用进程内盯守接管，已结束就结算（下载产物、记用量），查不了就标 `orphaned` 并在 `video_status` 中列出——**不假装还活着，也不重提付费**。

**对账要等凭据服务就绪（2026-10-15 真实 key 实测发现，commit `4e82796`）**：`credentials-local` 的服务初始化是异步的（先读凭据文件，读完才发布 `ctx.credentials`）。对账原本直接从 `apply()` 启动，这时 `ctx.get('credentials')` 还是 `undefined`，拿不到任何 key，于是把一条已经在 MiniMax 生成完、付了费的任务标成了 `orphaned`。fixture 是免 key 的回环服务，所以测试从来没暴露这个问题。现在对账挂在 `ctx.inject(['credentials'], …)` 上；组合里没有凭据服务时，宽限 15 秒后照常运行；凭据服务晚到或被替换时，立刻再查一次。

**`orphaned` 不再是死胡同**：只要任务有供应商 id、还没有产物、并且在两家都保证可查询的 7 天窗口内，启动时以及之后每 5 分钟都会再问一次供应商。查询不花钱，绝不重新提交。`orphaned` 的原因里写明底层错误，以及会自动重试到什么时候；结论没变时不重写台账（`Ledger.update` 在修改函数原样返回时跳过写盘）。原文"模型可对 `orphaned` 任务显式重新盯守"从未实现，现在改为自动进行。

凡是"供应商那边可能已经成功、付了钱、但我们没拿到产物"的情况，一律写 `orphaned`，不再写 `failed`（commit `8a5690a`、`19189a8`）：盯守连续 5 次查询失败后放弃、生成成功但下载失败、成功却没给产物 URL。`failed` 只留给供应商自己报告的失败。旧版本留下的这类 `failed` 行，用量补查发现供应商其实已成功时，也会转成 `orphaned` 去取回。

**同一行绝不能有两个盯守（commit `09bbd00`）**：两个盯守会把同一个产物下载两次到同一路径，并换掉第一个已经交给模型的播放 token。运行时维护一张 `watching` 表，盯守开始时登记、结束时注销；对账与定时重试都在台账写锁里检查这张表，以及这一行被选中时的状态。开机对账只处理"台账读入那一刻就在盘上"的行，因为等凭据服务期间工具已经在接受提交。定时重试也会重新接管不在表里的 `queued`/`running` 行：`job_kill` 或会话销毁只停了 job，供应商还在跑、还在计费，拖到下次重启产物 URL 可能已过期（commit `4f6e0c5`）。

**用量结算（commit `098be28`）**：盯守或对账在任务结束时，把供应商返回的用量记成 `billing`：`reported` 表示有数字；`none` 表示失败或取消的任务没报用量（MiniMax 失败任务返回 `{}`）；`unknown` 表示成功的任务却没带用量、7 天查询窗口关闭前没能问到、或供应商已从配置里删除——绝不按 0 计。没人盯到结束的任务（盯守被 kill、孤儿、本功能之前的旧行），在启动时和 5 分钟定时器里补查。凭据暂时拿不到、网络失败、偶发 404 都只算"这次没问到"，下次再问，直到窗口关闭（commit `4f6e0c5`；第一版把它们当成永久失败，审查指出会把整批任务永久记成 `unknown`）。

**提交顺序：先写意图再提交（2026-10-15）**：`generate()` 在发 POST 之前，先在台账里写一条带指纹的 `submitting` 记录（去重与并发检查在同一把写锁里再做一次，两个并发提交挤不过去）。工具在台账读完之前就已注册，所以提交与一切写入都先等 `ledger.ready()`，否则一次早到的提交既看不见已有的重复记录，又会把它们从磁盘上冲掉。之后按结果分三种：

- 供应商返回了任务 id → 补上 `providerTaskId`，转 `queued`，开始盯守。
- 明确失败（供应商自己的 HTTP 4xx 或 500 错误体），或请求根本没发出去 → `failed`，`error.code = 'not_submitted'`。供应商侧没有任务，所以这种记录**不拦重试**。
- 结果说不清（网络错误、超时、408 与 502/503/504/52x 这类超时或网关错误——上游可能已经接受了请求、2xx 却读不出 id、进程死在请求途中）→ `unconfirmed`，`error.code = 'submit_unconfirmed'`，文案写明"可能已在供应商侧创建并计费，请勿重复提交"。它在去重窗口内照样拦住同一指纹，`video_status` 照常列出；它**不占并发名额**，因为在没有列表接口的协议上它永远解不开。

本次调用的取消信号只在发送前有效（写意图之前最后检查一次）。POST 发出后改由 `requestTimeoutMs` 限时，调用被取消也会把提交跑完、记下 id 并开始盯守——中止一个已经发出的请求只会丢掉回执，丢不掉任务。

重启对账（`src/reconcile.ts`）先处理 `submitting` / `unconfirmed`，再处理 `queued` / `running`。遗留的 `submitting` 说明上个进程死在请求途中，先转 `unconfirmed`。方舟用任务列表 `GET {base}/contents/generations/tasks`（7 天窗口，每页 20 条，新的在前）找 `[submittedAt − 2 分钟, submittedAt + requestTimeoutMs + 2 分钟]` 内、同一模型、且没被台账里其他记录认领的任务：**恰好一个**就接管（补 id、转 `queued`，再走常规对账与盯守）；零个、多个、列表读不到、翻了 10 页还没翻到提交时刻、超过 7 天，都保持 `unconfirmed`，并把原因写进 error。列表项不带提示词，只有模型和时间，所以**同一模型下另有一条未解决记录与它的时间窗重叠时，一律不接管**：否则 A 可能领走 B 的任务，B 被报成"多半没建"，再提一次就付两次钱。同一账号下别的客户端在同一时间窗里建的任务也会成为候选，这是列表能给的极限，多于一个就不认。对账的每次写入都在锁内重查行状态，并跳过本进程正在提交的行，不会覆盖一条刚被正常提交补上 id 的记录，也不会给它再起一个盯守。`filter.model` 只认推理接入点 id（`ep-…`），所以模型名在客户端比对。MiniMax 与 `generic-openai-videos` 没有列表接口，只能如实展示。任何情况下都不自动重提。台账读入时也不丢行：不认识的状态读成 `orphaned`，`queued`/`running` 却没有供应商 id 的读成 `unconfirmed`。

**取消语义（两件不同的事）**：`job_kill` = 停止盯守（不再轮询，provider 侧继续跑）；`video_cancel` = 请求 provider 取消（协议支持时）。两者都要在工具/job 描述里写明，避免模型误以为 kill 就等于停止计费。

**接手的任务结束时通知会话（M3.5，§17.10）**：被开机对账或孤儿重试接手的任务没有 job，`tool-jobs` 不会替它通知。所以插件在这类任务结束时自己通知所属会话：

- 在 `agents.withoutInitiator` 里调用 `sessionController.resolveAgent`；agent 空闲时用 `followup` 唤醒，正忙时用 `inject` 放进收件箱；然后 `sessions.flush`。
- flush 成功后才写 `notifiedAt`。
- 被杀的盯守（`job_kill`、界面上停止、会话归档）和被接受的取消都标记为 `quiet`，不通知。
- 会话控制器在开机对账之后才就绪，所以三个宿主服务经 `ctx.inject` 等待；没就绪时通知只是等着，不算失败。

## 7. 供应商适配层（协议表）

模型引用格式 `providerId::modelId`（抄 `dsh-iris`，模型只搬引用、不展开密钥）。

| 协议 | 覆盖 | 状态 | 关键差异 |
|---|---|---|---|
| `generic-openai-videos` | OpenAI 兼容 `/v1/videos` 的在线通道：各类中转站、Sora 类供应商、自建网关 | **首期** | 提交/查询路径与 taskId/状态/URL 字段用 dot-path 配置，端点不硬编码 |
| `ark-seedance` | 火山方舟 Seedance（`doubao-seedance-*`） | **首期** | payload 形状与上一家不同（`content[]` 多模态 + `ratio`/`duration`/`watermark`），任务查询是 `GET /contents/generations/tasks/{id}`，按 `model` 名分流 |
| `minimax-video` | MiniMax 视频生成 V2（`MiniMax-H3` / `MiniMax-H3-Max`） | **已接**（2026-10-15） | `content[]` 与 Seedance 同形同角色名，但提交/查询路径、`task_id`、查询体包在 `task` 下、`aigc_watermark`、**无取消**；`resolution`/`duration` 必填 |
| `kling`（可灵） | 官方 API（AK/SK → JWT 签名）/ 官方 MCP（OAuth） | 二期 | 优先官方通道；OAuth 走 `mcp-remote` 时**不落任何 key** |
| `gemini-veo` | 浏览器登录态 | 二期，**默认关闭** | 前例明示 ToS 与封号风险，开启需显式确认 |

本地推理协议（原 `openai-videos` 的 mlx-serve 分支）**已撤销**：不再有 `rgb8` 帧解码、不再有 `pcm_s16le` 音频、不再需要本地 mux 与 ffmpeg 探测。产物一律是 provider 直接给出的 MP4 下载 URL。

能力矩阵（每个模型声明）决定参数校验与提示：`t2v / i2v / flf2v / s2v`、是否有原生音轨、支持的分辨率与宽高比、时长范围与是否离散、是否有原生水印开关、单次可生成条数、轮询间隔建议、**是否支持取消**、`authMode`（`api-key` / `oauth` / `none`）、是否异步任务制（部分通道是同步阻塞返回）。**不再有 `muxNeeded` 与帧数阶梯**（那是本地推理才有的约束）。

### 7.1 首期两家的实测形状（2026-10-13 查官方文档钉死）

**`ark-seedance`**（[创建](https://docs.volcengine.com/docs/ark/create-video-generation-task-api?lang=zh) / [查询](https://docs.volcengine.com/docs/ark/get-video-generation-task-api?lang=zh) / [列表](https://docs.volcengine.com/docs/ark/list-video-generation-tasks-api?lang=zh) / [取消](https://docs.volcengine.com/docs/ark/cancel-or-delete-video-generation-tasks-api?lang=zh)）

```
POST   {base}/contents/generations/tasks        Authorization: Bearer $ARK_API_KEY
  body: { model, content:[{type:'text',text}|{type:'image_url',image_url:{url},role:'reference_image'}|{type:'video_url',...}],
          ratio, duration, resolution, frames, generate_audio, watermark, seed, camera_fixed,
          return_last_frame, draft, service_tier, callback_url, execution_expires_after, priority }
  resp: { id: "cgt-…" }
GET    {base}/contents/generations/tasks/{id}
  resp: { id, model, status, content:{ video_url }, usage, created_at, updated_at, seed,
          resolution, ratio, duration, framespersecond, error }
GET    {base}/contents/generations/tasks?filter.status=…&page_size=…    # 列表，7 天窗口
DELETE {base}/contents/generations/tasks/{id}   # 只能取消**排队中**的任务；成功返回 {}
```

- 默认 base：`https://ark.cn-beijing.volces.com/api/v3`；产物 URL **有效期 24 小时**（Seedance 2.5 另有 100 次下载上限）→ 必须尽快落盘（§9）。
- 首期这一家**不需要 dot-path 配置**，字段名直接写在适配器里；只有 `generic-openai-videos` 需要（中转站形状不保证）。
- **模型目录（2026-10-14 按官方[创建视频生成任务](https://docs.volcengine.com/docs/ark/create-video-generation-task-api?lang=zh)与[模型列表](https://docs.volcengine.com/docs/ark/model-list?lang=zh)核对，固化在 `provider-presets.ts`）**：API 可调用的是 2.5 / 2.0 / 2.0 fast / 2.0 mini / 1.0 pro / 1.0 pro fast 六个；1.0 lite 与 Seaweed 只在控制台体验，不进预设。模型列表**拿不到在线目录**：管控面 `ListFoundationModels` 只认 AK/SK 签名，插件只持有推理用的 API Key，返回里也没有时长/分辨率等能力字段。

  | Model ID | 模式 | resolution | duration（秒） | generate_audio |
  |---|---|---|---|---|
  | `doubao-seedance-2-5-260628` | t2v / i2v / flf2v / s2v | 480p, 720p, 1080p（默认 720p） | 4–30，或 -1 | ✅ 默认 true |
  | `doubao-seedance-2-0-260128` | t2v / i2v / flf2v / s2v | 480p, 720p, 1080p, 4k（默认 720p） | 4–15，或 -1 | ✅ |
  | `doubao-seedance-2-0-fast-260128` | t2v / i2v / flf2v / s2v | 480p, 720p | 4–15，或 -1 | ✅ |
  | `doubao-seedance-2-0-mini-260615` | t2v / i2v / flf2v / s2v | 480p, 720p | 4–15，或 -1 | ✅ |
  | `doubao-seedance-1-0-pro-250528` | t2v / i2v / flf2v | 480p, 720p, 1080p（默认 1080p） | 2–12（另有 `frames`） | ❌ |
  | `doubao-seedance-1-0-pro-fast-251015` | t2v / i2v | 480p, 720p, 1080p（默认 1080p） | 2–12（另有 `frames`） | ❌ |

  `ratio` 全部取自 `16:9 / 4:3 / 1:1 / 3:4 / 9:16 / 21:9 / adaptive`，但有两条**按任务类型**的限制无法写成按模型的列表，留给供应商报错：2.5 的首帧/首尾帧任务只收 `adaptive`；1.0 的文生视频不收 `adaptive`。`duration: -1`（2.x 智能选时长）不进列表——不传 duration 就交给供应商的默认值（2.5 的默认正是 -1；2.0 系列文档没写默认值），不必让配置卡解释一个哨兵值。2.x 的参考视频/参考音频、视频编辑/延长、样片模式，适配器尚未接（`content[]` 只发文本与图片）。

**真实通道实测（2026-10-15，M2.5；`2.0-fast` / `2.0-mini`，480p，4 秒，16:9）**：

- **状态**：会返回 `queued`，随后 `running`、`succeeded`；**没有进度字段**。生成本身耗时 70–100 秒。
- **查询体多出的字段**：`service_tier: "default"`、`execution_expires_after: 172800`、`generate_audio`、`draft`、`priority`、`output_format: "mp4"`；成功后另有 `seed`、`framespersecond: 24`。
- **用量与 token 公式（已确认）**：`usage: { completion_tokens, total_tokens }`，两者相等。480p 16:9 的实际输出是 **864×496**，4 秒共 **97 帧**，`864 × 496 × 97 ÷ 1024 = 40594.5`，向下取整正好是返回的 40594。`2.0-fast` 与 `2.0-mini` 同分辨率、同时长下 token 相同；**输入图片不计 token**（图生、首尾帧任务也是 40594）。
- **产物**：H.264 + AAC 音轨（`generate_audio` 默认 true）。图生与首尾帧任务即使没传 `ratio`，返回的也是 `16:9`。
- **取消实际上做不到**：查询报 `queued` 后 0.1 秒发出的 `DELETE` 就被拒：`409 InvalidAction.RunningTaskDeletion`（"currently running"）。排队窗口太短，"只能取消排队中任务"在实践中几乎用不上。
- **提交时就校验素材**：首帧给不存在的 URL，直接 `400 InvalidParameter`，`param: "content[1].image_url"`；不建任务、不扣费。
- **错误体**：`{ error: { code, message, param, type } }`。账号未开通的模型返回 `404 ModelNotOpen`。`doubao-seedance-1-0-pro-250528` 返回的是 `404 InvalidEndpointOrModel.NotFound`（"模型或接入点不存在"）。**已核实（2026-10-15）**：官方[模型列表](https://docs.volcengine.com/docs/ark/model-list?lang=zh)（最近更新 2026-10-09）把 `1-0-pro-250528` 和 `1-0-pro-fast-251015` 都标为"即将下线"，没给日期；没找到单独的下线公告。两者仍留在预设里（已开通的账号可能还能调），标签加上 "(retiring)"，免得被选成默认模型（commit `f888d26`）。
- **内容审核错误码**（[错误码](https://docs.volcengine.com/docs/ark/error-codes?lang=zh)，2026-10-15）：`{Input|Output}{Text|Image|Video|Audio}SensitiveContentDetected`，带 `.PolicyViolation`（版权）、`.PrivacyInformation`、`.DeepFake` 等后缀；另有 `SensitiveContentDetected.*`（输入文本）与 `…RiskDetection`（风险识别产品）。输入侧在提交时就以 400 拒绝；输出侧在任务里失败。官方没写被拦的请求是否计费（只有第三方文章说不收），所以插件不做假设，只记录供应商报告的用量。
- **网络**：本机 Node 直连方舟偶发 `ETIMEDOUT`（curl 走系统代理所以正常），一次生成中有 4 次查询失败；盯守把它当作传输失败继续轮询，没有把任务判失败。

**`generic-openai-videos`**（OpenAI Videos 兼容面）

```
POST {base}/videos   { model, prompt, seconds, size }        → { id, status, progress?, … }
GET  {base}/videos/{id}                                       → { id, status, progress?, url?, … }
GET  {base}/videos/{id}/content                               → 二进制 MP4（有的中转在对象里回 url，两条都要支持）
DELETE {base}/videos/{id}                                     → 取消
status ∈ { queued, in_progress, completed, failed, cancelled }；completed 后取内容
```

- 已知差异（写进能力矩阵与降级路径）：`seconds` 有实现是字符串、有实现是数字；完成判定统一看 `status == 'completed'`，产物优先取 `url`/`data.0.url`（dot-path 可配），缺字段则回落到 `/content`。
- 该协议**必须允许覆盖四个路径与提取点**（`endpoints.submit/query/content/cancel` + `statusPath`/`resultUrlPath`/`idPath`/`errorPath`），因为中转站的字段层级不保证。

**`minimax-video`**（2026-10-15 按 [创建](https://platform.minimax.cn/docs/api-reference/video-generation-v2-create) / [查询](https://platform.minimax.cn/docs/api-reference/video-generation-v2-query) 核对）

```
POST {base}/v2/video_generation                Authorization: Bearer $MINIMAX_API_KEY
  body: { model, content:[{type:'text',text}|{type:'image_url',image_url:{url},role:'first_frame'|'last_frame'|'reference_image'}|…],
          resolution, duration, ratio, extra?, callback_url?, aigc_watermark }
  resp: { task_id: "424010985738629" }
GET  {base}/v2/query/video_generation/{task_id}   # 只查得到 7 天内的任务
  resp: { task: { id, model, status, error?:{code,message}, content?:{url}, resolution, duration, ratio, usage, … } }
status ∈ { queued, running, succeeded, failed, cancelled }
错误体是 OpenAI 风格 { type:'error', error:{ type, message, http_code }, request_id }，非 2xx 由 requestJson 统一带摘录抛出
```

- 默认 base：`https://api.minimax.cn`（路径自带 `/v2`，base 不带版本号）；产物 URL 有时效但文档未写多久，重新查询会给新地址 → 同样尽快落盘（§9）。
- `content[]` 与 Seedance 同形、角色名相同，适配器直接复用 `buildArkContent`；角色名仍取模型的 `frameRole*` 配置。
- **必填项在提交前拒绝，不替用户猜**：`resolution`、`duration` 必填且文档没有默认值；文生视频必须给具体 `ratio`（不收 `adaptive`）。首帧/首尾帧任务的 `ratio` 由图片决定，传了也被忽略，所以照传不拦。
- **没有取消接口**：适配器 `cancelable: false`，预设模型的 `cancelable` 也是 `false`，配置卡上不会显示成"可取消"。`cancelled` 只作为状态出现。
- 文档没有音轨开关，不发 `generate_audio`；`aigc_watermark` 显式发 `false`。
- 模型目录（固化在 `provider-presets.ts`，分辨率保留官方的大写拼写，适配器原样转发）：

  | Model ID | 模式 | resolution | duration（秒） |
  |---|---|---|---|
  | `MiniMax-H3` | t2v / i2v / flf2v / s2v | 768P, 2K | 4–15 |
  | `MiniMax-H3-Max` | t2v / i2v / flf2v / s2v | 480P, 768P（默认 768P） | 5–15 |

**真实通道实测（2026-10-15，M2.5；`H3-Max`，480P，5 秒）**：

- **状态**：**不出现 `queued`**，第一次查询就是 `running`；**没有进度字段**。生成本身 7–15 秒，比方舟快 5–10 倍。
- **查询体**：文档之外多出 `task_type: "generation"`；图生与首尾帧任务的 `ratio` 是**空字符串**。
- **用量**：运行中与失败时 `usage: {}`；成功后只有 `total_seconds`、`input_seconds`、`output_seconds`、`input_image_count`（0、1、2 正好是输入图片张数）。**文档里的 `prompt_tokens` / `completion_tokens` / `total_tokens` 都没出现**，所以计费依据取 `output_seconds`。
- **产物**：832×480、24fps、124 帧、5.18 秒，H.264 + **AAC 音轨**（虽然没有音轨开关）；URL 的 `Expires` 正好是 24 小时。
- **提交时不校验素材**：首帧给不存在的 URL，提交照样返回 200 和 `task_id`，约 1 秒后任务失败，`error: { code: "2013", message: "content[1].image_url: media not found (HTTP 404)…" }`（错误码是字符串），`usage: {}`。这意味着"提交成功"不代表素材没问题。
- **内容审核错误码**（[错误码](https://platform.minimax.cn/docs/api-reference/errorcode)）：`1026` 输入内容涉敏，`1027` 输出内容涉敏。文档没写被拦的请求是否计费。
- **HTTP 200 + 非零 `base_resp` 且无 `task_id`**（旧式错误返回，commit `8117d90`、本轮后续修复）：只有确定在开工前就拒绝的码才按"明确拒绝、未提交"处理——限流 1002/1041/2045/2056、鉴权 1004/2049、余额 1008、审核 1026/1027、token 限制 1039、非法字符 1042、参数 2013；1000 未知、1001 超时、1024 内部、1033 下游等其他码说明不了任务是否已建，保持 `unconfirmed`，以免放行重试、付两次钱。

  `ratio` 取自 `21:9 / 16:9 / 4:3 / 1:1 / 3:4 / 9:16 / adaptive`。尚未接：H3-Max 的 `extra.prompt_expansion_mode`（config schema 没有对应字段）、参考视频/参考音频、仅尾帧任务（`VideoMode` 里没有这种形态）、`callback_url`。

## 8. 配置与凭据

Config 用 **schemastery**（`@deepseek-ai/schemastery`，DSH 的设置层就是这个）声明；**设置命名空间就是 profile 行的 `id`**（`video-forge`），没有单独的注册调用。

> 两处与初稿不同，都是实测修正：**不是 zod**；**没有 `scope.watch`**——它全仓库不存在，活配置机制是 schemastery 的 `.volatile()` + `ctx.on('loader/volatile-update', …)`。volatile 字段解析出来是引用（要 `.get()` 取当前值），所以运行时每次操作都调一次 `snapshot(config)` 取一份普通值：这样既拿到最新配置，又不会在一次调用里看到新旧混杂的半个配置。工具与路由都按需读快照，**因此配置变化不需要重新注册任何东西**。

```jsonc

```jsonc
{ "enabled": true,
  "providers": [
    { "id": "ark", "protocol": "ark-seedance",
      "baseUrl": "https://ark.cn-beijing.volces.com/api/v3", "authRef": "ARK_API_KEY",
      "models": [{ "id": "doubao-seedance-1-0-pro", "modes": ["t2v","i2v"],
                   "durations": [5,10], "resolutions": ["720p","1080p"],
                   "aspectRatios": ["16:9","9:16","1:1"], "cancelable": true }] },
    { "id": "relay", "protocol": "generic-openai-videos",
      "baseUrl": "https://example-relay.example/v1", "authRef": "RELAY_VIDEO_KEY",
      "endpoints": { "submit": "/videos", "query": "/videos/{id}",
                     "resultUrlPath": "data.0.url", "statusPath": "status" },
      "models": [{ "id": "sora-2", "modes": ["t2v"], "cancelable": false }] }
  ],
  "defaultProvider": "ark", "defaultModel": "doubao-seedance-1-0-pro",
  "outputDir": null,                 // null → $DSH_HOME/dsh-video-forge/outputs
  "pollIntervalMs": 5000, "waitSecondsMax": 600,
  "dedupeWindowSeconds": 120, "maxConcurrent": 1,
  "retain": { "maxTasks": 200, "maxGiB": 20 } }
```

密钥解析顺序（**必须按对象解构**）：settings scope → `ctx.credentials.resolve(authRef)` 取 `.value` → 环境变量 `<PROVIDER>_API_KEY`。缺失时**带准确 key 名报错**，不做跨供应商静默回退。UI 只回 `sk-…末4位`。

> 前例踩过的坑：`ctx.credentials.resolve()` 返回 `{ value, source } | undefined`，而某个插件写的是 `typeof resolved === 'string'`，导致它**从未命中**、实际只跑环境变量。

### 8.1 配置界面（M2.1，2026-10-14）

配置卡的第一版把 `providers` 当 JSON 文本框编辑，默认供应商/默认模型是自由文本输入框。问题不在能力（文本框确实能表达一切），而在**它要求操作者先把 schema 背下来**：协议名、`authRef` 的命名约定、模型 id 的一个字符之差，都只能在运行时报错。改动如下：

| 原本 | 现在 | 为什么 |
|---|---|---|
| 默认供应商/默认模型 = 文本框 | **下拉选项**（供应商来自当前列表；模型来自所选供应商） | 二者必须是已声明集合里的元素，自由文本只能产生"未知供应商/未声明模型"这类运行时错误 |
| 新增供应商 = 手写 JSON | **预设目录下拉 + 添加**（`provider-presets.ts`：方舟 Seedance / OpenAI Sora / 自建网关或中转） | "本版本支持的供应商"是有限的、已知的；预设把协议、Base URL、`authRef`、起步模型一次填好，仍可逐项改 |
| 协议 = 字符串 | **下拉选项**（`SUPPORTED_PROTOCOLS`） | 协议名的唯一真值来自实现；文案走 locale（`config.protocol.<id>`），不复用协议名当界面文本 |
| 模式 = 字符串数组 | **四个复选框**（`VIDEO_MODES`） | 少一个模式就是一个运行时会被拒的请求 |
| 只能有 0/1 个供应商（要加就是整段重写） | **任意多个**，自动去重 id（`ark` → `ark-2`） | 同一家两条通道（如官方直连 + 自建中转）是正常配置 |

四条实现约束（都会在别处再遇到）：

1. **目录是数据，不是代码分支**。`provider-presets.ts` 不 import 任何适配器、任何 `node:` 内置，因此浏览器半区可以内联它；`SUPPORTED_PROTOCOLS` 是**单一声明**——`settings.ts` 的协议联合、`config.ts` 的 schemastery union、协议表 `providers/index.ts` 全部由它派生，并有一个编译期断言（`[Exclude<…>] extends [never]`）保证"实现了但没列进选项"不可能发生。预设的模型能力列表**故意留空**：按 `assertGeometry` 的语义，空 = "交给供应商决定"，凭空写一个时长才是真错。
2. **表单与 JSON 是一个值的两个视图，不是两份状态**：`edit` 只有三种形态——"未改动"、"行编辑（drafts）"、"文本编辑（text）"。行编辑后文本由表单重新生成；文本编辑后行由文本解析生成。保存时以**当前活着的那个视图**为准，且**文本视图原样写入**（不重新规范化），所以两种入口不会各写一半。JSON 视图收在 `<details>` 里，JSON 坏掉时自动展开。
3. **写之前先校验，且校验要能被读懂**：`validateDrafts` 返回带行号的 `DraftProblem`（供应商 id 空/重复、Base URL 空、模型 id 空/同供应商内重复），由 locale 组织成句子（如"第 3 个供应商没有 Base URL。"）。宿主 schema 仍是最终门禁，这里只是把错误从"保存失败"变成"改哪一行"。**JSON 视图也跑同一套校验**，否则文本框就成了绕过校验的后门。
4. **表单没露出的字段原样带过**（`rest`）：`endpoints`（dot-path）、`sizes`、`pollIntervalMs`、`frameRole*` 等仍只能从 JSON 编辑，但一次行编辑**不会**把它们丢掉——"表单没显示"不等于"可以删除"。

> 界面细节记录的坑：**带值的 key 会导致输入框失焦**。行与模型的 React key 必须用索引（这些行是按位置编辑的），用 `provider.id` 当 key 会在每次按键时重建整张卡片。同理，列表类字段（时长/分辨率/宽高比）以**文本**为准、按键即解析：严格受控的数组会让 `5, 1` 在输入中途被改写成 `5`。另外，从 JSON 派生的 drafts 必须 `useMemo` 在解析结果上——每次渲染新建数组会让凭据 effect 无限重跑。

## 9. 产物与播放

> 2026-10-16 起本节描述 M3.2 之后的实现（规划见 §16.2，实施记录见 §17.7、§17.8）。

- **落点**（提交前决定，记进台账 `destination`）：
  - 工作区对话的产物落在 `<工作区>/<renders>/<shot>/vNNN.<ext>`，`renders` 目录可在 `video-project.yaml` 里映射，`shot` 默认沿用续拍来源，否则为 `untitled`。
  - 旁边放说明文件 `vNNN.json`（提示词与实际发送的提示词、风格、角色、参数、素材——工作区内的写成相对路径，工作区外的只留文件名与摘要——、`from`、供应商任务 id、用量，不含金额），方舟的尾帧放在 `vNNN.last.jpg`。
  - 工作区第一次产出时，再写一份带注释的 `video-project.yaml` 和只含 `*` 的 `renders/.gitignore`（已存在就不动）。
  - 没有会话的调用落 `$DSH_HOME/dsh-video-forge/outputs/<localId>/`（目录 `0700`、文件 `0600`）。
- **提交前拒绝，不花钱**：会话档位为 `read-only` 或 `unknown`；拿不到 `ctx.fs`；工作区不在本机（SSH，按宿主 `verifyDesktopPath` 的同一办法判断）或已被删除；`renders/<shot>` 路径上有文件、悬空链接或不可写目录挡着；`workspace-write` 下真实路径在工作区外。
- **交付**（下载完成后；watch 与开机对账两条路径共用 `deliverArtifact`）：
  - 先照旧下载到 `$DSH_HOME`，再重新确定档位（提交时记录的与会话当前的取更严）。
  - 视频用 Node `fs` 写（`ctx.fs` 只能写文本）：先在目标目录里放暂存副本，再用 `link(2)` 发布成下一个空闲的版本号。版本号要大于目录里任何 `vNNN.*`，也要大于台账里记过的版本，所以不会覆盖，也不会重发已删除的号。不支持硬链接的文件系统改用独占创建占位文件。
  - 说明文件、清单和 `.gitignore` 经 `ctx.fs.writeText(createIfAbsent)` 按会话策略写，宿主自己会拦截。
  - 权限按用户的 umask。
  - **交付永不抛错**：任何一步失败，视频都留在 `$DSH_HOME`，`artifact.location.reason` 写明原因。下载副本等台账记下交付结果之后才删。
- **路由**：`ctx.webServer.register({ kind:'prefix', path:'/video-forge/media', handler })`，形态 `GET|HEAD /video-forge/media/:taskId/:token/:name`。
  - 路径只从台账解析，绝不接受客户端传来的路径；`:name` 仅作展示。每个产物一个 128-bit 随机 token，`taskId + token` 完全匹配才命中。
  - 实现了 Range / 206（内置播放器起播与拖动依赖它）；`private, no-store`、`nosniff`、沙箱 CSP。
  - **工作区产物**先以 `O_NOFOLLOW | O_NONBLOCK` 打开，再要求真实路径仍等于写入时记录的路径、该路径上的文件就是已打开的句柄（`dev`/`ino` 相同）、并且是普通文件；否则 403，不跟随替换后的路径。文件不在了返回 410，卡片据此显示"已移走或删除"。
- **Range 流路由（M5）**：`ctx.connection.fetch.register` 注册的 `GET|HEAD /api/video-forge/stream?path=…[&sessionId=…]`，挂在页面同源的 `/api` 下。它是**"路径只从台账解析"这条不变量的唯一例外**，理由是两条路由的门不同：媒体路由走插件自己的信任门，所以只能认台账里的 token；流路由走 harness 自己的连接通道（浏览器凭据 + **只有 owner peer 能到**），读的是这个用户本来就能用 `/api/file` 取的普通文件，加 Range 不增加可达范围。
  - 只服务 mp4；`path` 是绝对路径（文件查看器从 `stat` 拿到）或会话相对路径（面板从目录列表拿到，按该会话的 `cwd` 解析，会话不在时 409）。
  - 用 `ctx.fs.readByteRange` 一次读 1 MiB 窗口、用 `ReadableStream` 连续吐；所以 `bytes=0-` 不会把整片读进内存，SSH 工作区也只搬窗口。窗口读为空（文件在读的过程中变短）直接让 body 报错，避免一个"成功"的截断响应。
  - 后端拒绝只回 `FS_*` 代码、不回消息（与 `/api/file` 一致），非 FS 错误按宿主故障 500；`private, no-store`、`nosniff`、沙箱 CSP。
  - 路由与"可用"标志在同一个 effect 里注册和撤销；重复注册只记一条 warning 并让浏览器半区回退到 `/api/file`（20 MiB 封顶、无 Range），`overview` 的 `features.stream` 告诉面板该指望哪条路。
- **容量**：`retention` 只统计 `$DSH_HOME` 里的产物（工作区里的视频是用户的文件）；按 `maxGiB`/`maxTasks` 给提示，清理永远显式，不自动删。

## 10. 日志与回放

不新增会话事件：任务与产物都通过既有 `tool/result` 承载（`presentationMeta` 提供卡片事实）。presenter 必须是 `args`（+结果）的纯函数，禁止在 `presentCall` 里读文件或时钟。若后续要把"素材已注册为交付物"变成模型可见输入，再按"模型可见 ⟺ 记日志"补 `SessionEventMap` 成员并同步 TS/Python SDK 期望输出。

## 11. 安全、权限与合规

- **市场能力声明**：会用到 `network`、`fs-write`、`credentials`（**不再涉及 `shell`**：没有 ffmpeg 探测，也不 spawn 任何命令）。声明与实际行为必须一致。
- **审批**：模型工具调用走 DSH 既有审批与权限档位，插件不自行放宽。
- **密钥**：只留宿主进程，浏览器只看到掩码与 token 化媒体 URL。
- **流路由的认证（M5）**：`/api/video-forge/stream` 挂在 harness 的 `/api` 连接通道上——宿主/来源校验、浏览器凭据、以及"非 owner principal 一律 403"都由连接服务做，插件这一侧不再重复写信任门（写了反而会与 harness 的策略分叉）。媒体路由 `/video-forge/media` 的信任门不能丢：它不在那条通道上。
- **自有路由的 auth 策略显式声明（2026-12-14）**：dsh 0.2.x 的 `WebRoute` 没有 auth 字段（注册即成匿名可达），0.3.0 加了 `auth` 且**默认 `required`**。两条自有路由都写 `auth: 'anonymous'`，理由各自成立：媒体路由的门是路径里那 128 位 token（harness 不认识它），面板 API 由已经登录的页面读取。写成显式声明而不是跟着默认值走，是因为这个默认值已经变过一次；`auth` 字段在 0.2.x 的宿主上会被忽略，所以声明对两条线是同一份代码。
- **合规**：`gemini-veo`（浏览器 cookie 逆向通道）默认关闭并显式警告；优先可灵官方 API/MCP 等有授权的通道。
- **上游预稳定**：声明 `dsh.engines.dsh` + 锁步 peer，并用既有的四级证据链做定期兼容性巡检。

## 12. 测试矩阵

| 层 | 必须覆盖 |
|---|---|
| real-composition | 用真实 `cordis.yml` 走 Loader 启动，断言工具注册、路由注册、设置卡片、卸载后全部撤销（HMR dispose） |
| 呈现 | presenter 纯函数 + 用录制会话回放（keyless recorded snapshot） |
| 台账 | 提交→轮询→完成→**重启恢复**；`orphaned` 判定；原子写与并发写 |
| 路由 | token 正确/错误/伪造、Range 206、越权路径、超限响应 |
| 凭据 | 解析顺序、**对象解构**（防前例那个恒不命中的坑）、掩码输出、缺 key 报错文案 |
| 协议 | 对 `fixtures/` 的假 provider 跑通提交/轮询/终态/失败/取消五条路径；dot-path 提取与缺字段降级 |
| 纪律 | 重复提交拦截、并发上限、`job_kill` 与 `video_cancel` 语义区分 |
| 校验 | 互斥参数、体积上限、能力矩阵约束（分辨率/时长/宽高比） |
| i18n | 无硬编码文案（走字典） |
| 可选 | **真实在线 API e2e**（有 key 才跑，无 key 自动跳过） |

**已落地（120 例，`pnpm check`）**：台账 11（损坏隔离、并发写、id 序列、token 成对校验）、协议 19（dot-path、方舟角色/状态映射、中转站路径与 state 归一化、几何与能力校验）、媒体路由 14（真 socket：200/206/416/HEAD/404/405）、工具面 17（互斥、几何、去重、并发上限、取消、导出）、fixture 端到端 9（两种协议的成功/失败/取消/放弃/进程内驱动）、**面板 API + 信任门 13**（真 socket + 伪造 socket：403、掩码不泄漏、提交/取消/导出、错误映射）、**座位策略 5**（主位/回退/晚到迁移/重入/释放）、**客户端注册 7**、**卡片推导与渲染 11**、**配置卡写路径 14**（jsdom + testing-library：path op 形状、非法 JSON 拒写、拒绝态、密钥写入/清空/只读/空值拒发/拒绝信息原样显示/**值不回显也不残留在 DOM**）。绝大多数用例不依赖 DOM；只有配置卡那 14 例用 jsdom，卡片渲染用 `react-dom/server`。

**2026-10-19（M5）后为 420 例**：新增 Range 流路由 21（200/206/416/HEAD、窗口化读取、`bytes=-N`、两种路径形态、拒绝映射只回代码、文件变短、请求中止）、真实 `HostConnectionService` 装配 2（owner 可达、dispose 撤销、重复注册只 warning）、面板投影与上限 5、面板纯模型 23（合并去重、三种范围、分组排序、两种播放 URL、地址编码、格式化）、面板渲染 7（默认展开最新、互斥收起、查看器地址、流路由 vs token 源、分组、范围 chip、加载/空/失败/扫描失败）、客户端注册 3（page tab、mp4 定义、无服务时不挂）、卡片入口 4（交给查看器的路径、面板按钮、无 owner props、产物缺失）、mp4 渲染器 5（URL、loaded 上报、回退链、失败/加载态、后缀声明）。

**2026-10-15（M2.5）后为 229 例**：新增先写意图再提交、凭据晚到与孤儿重试、用量解析与结算、供应商错误体、取消被拒后报告真实状态、等凭据期间提交的行不被重复盯守、下载失败与失联转孤儿再取回、被 kill 的盯守由重试接管。fixture 改为回放当天录下的真实响应形状，并新增 MiniMax 模式与"产物下载失败"选项。

## 13. 验证纪律（隔离实例，硬性）

**验证一律另起实例，绝不使用正在运行的 dsh。**

> 2026-10-19（M5）起，隔离实例的 CLI 用 npm 实包 **`@deepseek-ai/dsh@0.2.1-rc.2`**，插件的 devDependencies 同步钉在 0.2.1-rc.2；`peerDependencies` 区间不变。M2–M4 的记录用的是 0.2.0-rc.2。
>
> 2026-11-26 复核：npm `latest` 与日常在跑的那个 checkout 都已是 **0.2.2-rc.5**，而 devDependencies 仍停在 0.2.1-rc.2。这是声明滞后，不影响加载：宿主 `plugin-compatibility.ts` 的 `satisfies()` 固定 `includePrerelease: true`，`^0.2.1-rc.2` 的上界 0.3.0 覆盖 0.2.2。**核对版本以当次 `npm view @deepseek-ai/dsh dist-tags` 为准**，别照本文的历史值。
>
> **2026-12-14 兼容性更新：声明与 devDependencies 一起升到 0.3.0-rc.1，并保留 0.2.x 支持。** 当次信号：npm `dist-tags` = `next` 0.3.0-rc.1 / `latest` 0.2.2-rc.5 / `alpha` 0.3.0-alpha.1，日常在跑的 checkout 就是 tag `dsh-v0.3.0-rc.1`。
>
> **这不是"声明滞后"，是已经断了的加载。** 上一版的 `engines.dsh: ^0.2.0-rc.1 || ^0.2.1-rc.2` 在 0.3.0-rc.1 宿主上**被判为不满足**：宿主 `satisfies()` 带 `includePrerelease: true` 时，`^0.2.1-rc.2` 的上界归一成 `<0.3.0-0`，而 `0.3.0-rc.1 > 0.3.0-0`，于是整段区间落空（0.2.x 宿主照旧满足，所以 11-26 那次只对 0.2.2 复核就看不出来）。两个可复现的证据：`evaluatePluginCompatibility({engines:{dsh:'^0.2.0-rc.1 || ^0.2.1-rc.2'}}, {}, '0.3.0-rc.1')` 返回不兼容；在 0.3.0-rc.1 的隔离实例里 `dsh plugin add dsh-video-forge@0.4.0`（npm 已发布的那版）→ exit 1 `installation rejected … incompatible with dsh 0.3.0-rc.1`。同一个原因解释了用户正在跑的 3080：profile 用 `link:` 挂本仓库，条目按这条声明被跳过，所以插件的自有路由答 404。
>
> 声明现在是 `^0.2.0-rc.1 || ^0.2.1-rc.2 || ^0.3.0-rc.1`，peer 同步加第三段，`@deepseek-ai/cordis` peer/dev 提到 `~4.2.0` / `4.2.0`（宿主 0.3.0-rc.1 用 4.2.0），`cordis-plugin-loader` 1.2.0，运行时依赖 `schemastery ~3.20.0`（宿主 3.20.0）。`dsh-client-ui-settings-plugins` 从 devDependencies 移除：0.3.0 不再发布这个包（详见 §5 座位表）。本仓库 devDependencies 只钉一条线，所以**测试套件对应的是 0.3 线**；0.2 线由"同一份 `src/` 对 0.2.2-rc.5 类型 `tsc --noEmit` 通过"+ 隔离实例实装冒烟支撑，不要把它读成"0.2 上跑过全量测试"（TODO C18）。

- 正在运行的实例是 `http://127.0.0.1:3080/`（`DSH_HOME=~/.dsh`、profile `web`），它是用户的工作环境：往里装插件、改设置、跑付费生成都会污染真实配置与会话。
- 验证实例固定参数：

  ```
  DSH_HOME=/tmp/dsh-video-studio-verify/home      # 独立身份：独立凭据、独立设置、独立会话
  dsh web --port 34781                            # 独立端口，避开 3080
  CLI: npm 实包 @deepseek-ai/dsh@0.2.0-rc.2        # 不用本地 checkout 的 dev CLI
  代码: /tmp/dsh-video-studio-verify/shadow        # 隔离影子副本，原仓库保持 clean
  ```

- 上面和下文出现的 `/tmp/…` 都是**配方产物**，每次按这三行新建；它们不是可供回访的目录（`/tmp` 会被系统清理）。要留证据就留在仓库里，不要把结论指向临时路径（记忆 `rule-no-tmp-asset-references`）。
- 为什么不用本地 checkout 的 dev CLI：`~/.local/bin/dsh` 是指向本地仓库 `apps/cli/src/bin.ts` 的 wrapper，其 HEAD/tag/工作区状态会污染"通道级"结论（记忆 `wu-compat-verification-negative-control-and-real-cli-b3e0b116`）。任何兼容性/可安装性结论必须建立在 **npm 实包 + 隔离 `DSH_HOME` + 隔离影子副本** 上。
- 加**负对照**：跑一个必然失败的门禁用例（如 peer 区间 `^0.0.1` 的假插件）确认门禁真的在拦，否则 exit 0 无法区分"通过"与"没跑"。
- 收尾必须清理：`job_kill` **不会**杀掉宿主孙进程，会留下仍占端口的孤儿 host。收尾用 `job_list` + `ps`（核对 `cwd` 与 `DSH_HOME`）+ 端口检查，确认进程已退出后再删临时目录（记忆 `wu-job-kill-orphans-background-host-process-a997869b`）。
- 在线 API 验证分两档：**离线 fixture**（`fixtures/` 里的假 provider，仿真首期两家协议的请求/响应形状）覆盖全链路回归；**真实 key e2e** 只在有 key 时手工跑一次，结果回写本文。fixture 只能证明"我们的形状假设自洽"，不能替代真实通道证据——这条差距要在交付话术里说清。
- **环境必须清干净**：DSH 会通过环境变量把"我是哪个实例"传下去（`DSH_HOME` / `DSH_PROFILE` / `DSH_PROFILE_DIR` / `DSH_SESSION_ID` / `DSH_SHELL` / `DSH_WEB_URL`）。从当前会话里直接起第二个实例会**继承**这些值，`--profile web` 会立刻报 `select a profile only once`。验证实例要这样起：
  `env -u DSH_PROFILE -u DSH_PROFILE_DIR -u DSH_SESSION_ID -u DSH_SHELL -u DSH_WEB_URL DSH_HOME=/tmp/… dsh web --port 34781 --no-open`
  （`--no-open` 是必须的：默认会去开你桌面上的浏览器。）

**2026-12-14 兼容性实测（隔离实例，端口 34783，npm 实包 `@deepseek-ai/dsh@0.3.0-rc.1`，插件用 `pnpm pack` 的 tarball）**：

| 检查 | 结果 |
|---|---|
| 版本门禁求值（宿主自己的函数） | `evaluatePluginCompatibility(manifest, {}, v)`：`0.2.0-rc.2` / `0.2.2-rc.5` / `0.3.0-rc.1` / `0.3.0` / `0.3.9` → `undefined`（兼容）；`0.4.0` → 报 `engines.dsh` 不满足。别用裸 semver 判（`includePrerelease` 是宿主的例外规则） |
| 安装门禁（正向） | `dsh plugin --profile web add dsh-video-forge-0.4.0.tgz` → exit 0，无 preflight 拒绝 |
| 安装门禁（**负对照**） | 同环境装一个 `engines.dsh: ^0.0.1` 的假包 → exit 1，`installation rejected … incompatible with dsh 0.3.0-rc.1`，并回滚 `package.json` / 锁文件 / `node_modules`。门禁真的在跑 |
| 安装门禁（**回归对照**） | 同一环境装 **npm 已发布的 `dsh-video-forge@0.4.0`**（旧声明）→ exit 1，`incompatible with dsh 0.3.0-rc.1: requirements {"engines.dsh":"^0.2.0-rc.1 || ^0.2.1-rc.2"}`。这条就是这次更新的原因，也解释了正在跑的 3080 为什么没有这个插件 |
| composition | `--profile web --dump-config` 里有 `id: video-forge / name: dsh-video-forge`，无跳过与不兼容标记 |
| 启动层 | `__DSH_BOOT__` 报 `release 0.3.0-rc.1`（commit `644b8bf`）、94 个 entries，含 `dsh-video-forge` 与其 `inject` 9 项；客户端 bundle `GET /plugins/??dsh-video-forge/client.js` → 200、234,991 B，包内可查到 `settings.section`、`plugins.bundle.config`、`video-forge.model`、`video-forge.badge` |
| 自有路由（匿名可达） | `GET /video-forge/api/overview` → **200**。这条同时是 `auth: 'anonymous'` 声明的证据：0.3.0 的默认 policy 是 `required`，不写这一句就会 401/503 |
| `/api` 通道仍然受控（负对照） | `GET /api/video-forge/stream?path=…` 不带 cookie → **401**（harness 的 `/api` 门）；带启动时打印的 token cookie → 路由被命中，由插件处理器回答（指向不存在的文件时 404） |
| 真浏览器（headless Chromium，playwright-core） | console/page error **0**；对话栏出现「Video model」chip（`conversation.input.right`）；Plugins → Video Forge 详情页里 `[data-plugin-config]` 正好 **1 处**，`Default provider` / `Default model` / `Save` / `Provider` / `Artifact directory` 全部在渲染结果里（主位 `plugins.bundle.config` 仍是它落的位置） |
| 0.2 线冒烟（同一 tarball，端口 34784，npm 实包 `0.2.2-rc.5`） | 安装 exit 0；`__DSH_BOOT__` 报 `release 0.2.2-rc.5`（commit `3f85d88`）、76 个 entries，含本插件；`GET /video-forge/api/overview` → 200 |
| 测试套件 | `pnpm run build` + `pnpm test` 对 0.3.0-rc.1 的 devDependencies：**798 通过 / 8 跳过**（57 个文件，2 个跳过的是需要外部程序的用例）。同一份 `src/` 对 0.2.2-rc.5 类型 `tsc --noEmit` 通过（只 `src`+`fixtures`，因为测试里装配 0.3 才有的 `connection.authentication`） |
| 收尾 | `lsof` + `ps` 复核 34783 / 34784 均已释放、无孤儿进程；用户在跑的 3080 实例全程未被使用 |

这一轮修掉的三处真实断裂（都不是声明问题，是 0.3.0 的行为变化）：`settings.plugins.tab` 座位被删（→ `settings.section` 回退）、`HostConnectionService` 的凭据校验拆成独立服务 `connection.authentication`（宿主构造改成两参数，测试按新装配重建）、`WebRoute.auth` 默认从"匿名"变成 `required`（→ 显式声明，见 §11）。

**2026-10-13 隔离实例实测结果（`DSH_HOME=/tmp/dsh-video-studio-verify/home`、端口 34781、npm 实包 `@deepseek-ai/dsh@0.2.0-rc.2`）**：

| 检查 | 结果 |
|---|---|
| 安装门禁（正向） | `dsh plugin --profile web add dsh-video-forge-0.1.0.tgz` → exit 0 |
| 安装门禁（**负对照**） | 同环境装一个 peer 区间 `^0.0.1` 的假插件 → exit 1，报 `installation rejected … incompatible with dsh 0.2.0-rc.2`。门禁是真在跑，故上面的 exit 0 才有意义 |
| composition | `--profile web --dump-config` 里出现 `id: video-forge / name: dsh-video-forge`，无「跳过/不兼容」 |
| 客户端半区 | 启动载荷里含 `dsh-video-forge/client.js`；combo 包（10.4 MB，HTTP 200）里能查到本插件的注册 id、英文卡片文案 `Generation failed` 与中文 `取消视频任务`——说明卡片与双语字典都被真实装载 |
| 宿主半区（长任务真链路） | 往台账塞一条 `running` 任务、重启实例：对账 → 查 provider → 仍在跑 → **进程内接管盯守** → 轮询到 `succeeded` → 下载 64 KiB 到 `$DSH_HOME/dsh-video-forge/outputs/v-20261013-0001/v-20261013-0001.mp4`（目录 `0700`、文件 `0600`）→ 台账落 `succeeded` + 128-bit token |
| 媒体路由（真 HTTP） | `GET /video-forge/media/<task>/<token>/x.mp4` → 200、`video/mp4`、`accept-ranges: bytes`、`private, no-store` + `nosniff` + 沙箱 CSP；`Range: bytes=100-199` → **206 + `content-range: bytes 100-199/65536`**；错 token → 404；落地字节与磁盘文件 sha256 一致 |
| 收尾 | `job_kill` 之后用 `lsof` + `ps` 复核 34781 / 34799 已释放、无孤儿进程；用户正在用的 3080 实例**全程未被使用**（未认证、未安装、未触发任何生成） |

**尚未被证据覆盖**（2026-10-13 时）：真实在线通道（本机凭据库里只有四个 LLM key，没有任何视频供应商 key；本机在用的中转也只提供文本/图像模型，没有视频模型）与真实浏览器里的播放/卡片观感。方舟与 MiniMax 的真实通道已在 2026-10-15 补上（见本节末）。

**2026-10-13 M2 追加实测（同一隔离实例，全新 profile 重装）**：

| 检查 | 结果 |
|---|---|
| 客户端半区（M2 座位） | combo 包（10.5 MB，HTTP 200）里能查到 `plugins.bundle.config`、`sidebar.panellist`、`shell.overlay`、`video-forge/api` 与中英文案（`视频工坊` / `Video workbench`）——两个新座位与工作台确实被装载 |
| 信任门 | `GET /video-forge/api/overview` 从回环 → 200；从伪造的非回环 socket → 403（单测覆盖）；`GET /` 仍 401（harness 自己的登录墙），说明面板 API 的放行策略与 UI 登录墙是**两件独立的事**，前者按 §5 的回环/配对门 |
| **面板提交真实跑通** | `POST /video-forge/api/generate` → 200，任务落台账；宿主进程内盯守把 fixture 轮询到 `succeeded`，下载 64 KiB 到 `$DSH_HOME/dsh-video-forge/outputs/v-20261013-0001/`（`0700/0600`）；`overview` 随后返回 `progress: 1` 与文档相对的 `playUrl` |
| 播放链路 | 面板给出的 `playUrl` 直接 `GET` → 200 `video/mp4` + `accept-ranges`；`Range: bytes=0-99` → 206；**sha256 与宿主写入的文件一致** |
| 密钥写入通道存在 | 浏览器运行时确实装载了 `credentials` remote：预加载批次里能找到 settings-controller 生成的 remote client（`describe` 参数/结果 codec 齐全），方法签名与卡片调用的一致（`describe(refs[])` → `Record<ref,{configured,source?,writable}>`、`set(ref,value)`、`unset(ref)`） |
| 密钥状态（掩码） | 往隔离 `$DSH_HOME/.credentials.yaml` 写入 `ARK_API_KEY` 后，`overview` 返回 `{configured:true, source:"file", masked:"sk…1234"}`，且响应体**不含密钥值** |

**2026-10-14 M2.1 追加实测（配置界面；隔离实例 + 真浏览器）**：

环境同上（`DSH_HOME=/tmp/dsh-video-studio-verify/home`、端口 34781、npm 实包 `@deepseek-ai/dsh@0.2.0-rc.2`）。这次不只看字节：`dsh web` 启动时会打印带 token 的地址（`http://127.0.0.1:34781/?token=…`），因此可以用真浏览器把界面走一遍——**上一版"没在真浏览器里看过"的缺口这一轮补上了**（浏览器侧用 `agent-browser` 驱动一个独立 Chrome，不碰用户的浏览器）。

| 检查 | 结果 |
|---|---|
| 安装与装载 | 删掉隔离 profile 重新 `dsh plugin --profile web add dsh-video-forge-0.1.0.tgz` → exit 0；装完的 `lib/client.js` 与仓库构建产物 **sha256 一致**（同版本 tarball 重装会被 pnpm 判 up-to-date、复用旧字节——这一步必须删 profile 重装，见 §13 纪律） |
| 界面到位 | Plugins → Video Forge 详情页里，配置卡渲染出：供应商行、**协议下拉**（`Volcengine ARK · Seedance` / `OpenAI-Videos compatible`）、**"添加供应商"下拉**（方舟 / OpenAI(Sora) / 自建网关）、**默认供应商下拉**（选中的 `fixture`）、**默认模型下拉**（`Fixture Seedance (doubao-seedance-fixture)`）、模式复选框、能力列表、限额与存储字段——即 §8.1 的每一条都在真实宿主里生效 |
| 从预设加一个供应商 | 选 `OpenAI (Sora)` → 点 Add → 出现第二张供应商卡片，**协议已被预设置为 OpenAI-Videos compatible**、`authRef` 为 `OPENAI_API_KEY`、模型为 `sora-2`；凭据行在同一次渲染里多出 `OPENAI_API_KEY` 一行（凭据行跟随编辑中的列表，不是跟随已保存的配置） |
| **保存真的落进宿主** | 点 Save 后卡片显示 `Saved`；随后宿主自己的视图 `GET /video-forge/api/overview` 返回**两个** provider：`fixture / ark-seedance / http://127.0.0.1:34799/api/v3` 与 `openai / generic-openai-videos / https://api.openai.com/v1 / models=[sora-2]`——浏览器编辑 → 宿主配置 → 插件运行时这条链是通的 |
| **客户端校验真的拦得住** | 再加一个"自建网关/中转"预设（Base URL 为空）→ Save → 卡片报 `Save failed` + **`Provider #3 has no base URL.`**，且**没有**发出任何写请求（配置仍是上面那两个 provider） |
| 收尾 | 浏览器 `close --all`；`lsof -nP -iTCP:34781` 为空、`ps` 无遗留宿主进程；用户的 3080 实例（PID 75498）全程未被触碰 |

**2026-10-15 M2.5 真实通道实测（同一隔离实例；用户在隔离实例的配置卡里自己填入方舟与 MiniMax 的 key，key 从未经过对话）**：

方法：在隔离实例与供应商之间放一个本地录制代理（`127.0.0.1:34800`），把两家的 `baseUrl` 指过去。代理原样转发、记录每次请求与响应体，`Authorization` 头不进日志，长字符串（base64 图片、签名 URL）截断。请求经面板 API 提交；素材是从第一条产物里用 ffmpeg 截的首帧和尾帧（ffmpeg 只用于验证，插件不依赖它）。

| 编号 | 场景 | 结果 |
|---|---|---|
| M1–M3 | MiniMax 文生 / 首帧 / 首尾帧 | ✅ 全部成功，7–15 秒；形状见 §7.1 |
| M4 | MiniMax 首帧给不存在的 URL | 提交 200，约 1 秒后失败 `2013`，`usage: {}` |
| M5 | MiniMax 提交后立刻重启 | ❌ **发现缺陷**：凭据服务未就绪，任务被标 `orphaned`（§6）。修复后启动对账自动取回，产物落盘、状态 `succeeded` |
| 探测 | 方舟 5 个模型 | 账号起初一个都没开通：4 个 `ModelNotOpen`，`1.0-pro-250528` 为 `InvalidEndpointOrModel.NotFound`；不扣费。用户开通后重试 |
| A1–A3 | 方舟 `2.0-fast` 文生 / 首帧 / 首尾帧 | ✅ 全部成功，72–108 秒；token 公式确认（§7.1） |
| A4 | 方舟首帧给不存在的 URL | 提交时 `400 InvalidParameter`，不建任务 |
| A5 | 方舟提交后立刻取消 | 取消被拒 `409 RunningTaskDeletion`，任务跑完并计费 |
| — | `2.0-mini` 文生（计划外） | 原想用"未开通模型"做免费的报错测试，结果它已开通，产生一笔计划外扣费；40594 token |
| A6 | 方舟提交后立刻重启（修复后） | ✅ 重启前 `queued`；重启后对账查到 `running`，进程内接管，约 60 秒后 `succeeded`，产物与 40594 token 用量入账；未重提 |
| 用量补查 | 修复后首次启动 | ✅ 之前 10 条已结束任务自动补齐用量：方舟 4 × 40594 token，MiniMax 4 × 5 秒，失败那条为 `none`，提交即被拒的行保持为空 |
| 报错 | 修复后，方舟传无效 URL | ✅ 面板 API 返回 `HTTP 400: InvalidParameter — The parameter content[1].image_url … not valid` |
| 孤儿取回（免费） | 把 A6 的行改成"孤儿、无产物"并挪走文件，重启 | ✅ 开机对账从方舟重新下载产物，回到 `succeeded` |
| 旧版"失败"行取回（免费） | 把 A2 的行改成旧版本会留下的"`failed`、无产物、无用量"，重启 | ✅ 开机用量补查发现供应商已成功，转为孤儿；297 秒后定时重试把产物取回 |
| 最终构建冒烟 | 装最终构建后重启 | ✅ 台账逐行不变，overview 正常，日志无错误 |

**计费合计（以账单为准）**：方舟 6 条成功任务（A1、A2、A3、A5、计划外的 `2.0-mini`、A6），每条 40594 token，共 243,564 token；MiniMax 4 条成功任务（M1–M3、M5），共 20 秒输出；失败、被拒的请求供应商均未报告用量。

**由此修复的偏差**（commit `4e82796`、`fee00e2`、`098be28`、`c1180dd`）：重启对账等凭据服务、孤儿自动重试；报错带上供应商的错误码与原话（此前面板与工具只显示 `HTTP 404`）；用量入台账并在 7 天内补查；取消被拒时查一次供应商、报告真实状态（此前回显台账里过时的 `queued`）；fixture 按真实形状回放。

**独立审查（三轮，代码审查代理，未改文件）**：第一轮指出两个回归和一个旧缺陷——等凭据期间提交的行会被重复盯守、台账读取失败会成为未处理的 Promise 拒绝而让宿主退出、放弃轮询与下载失败把付过费的任务写成 `failed` 后再无人过问——由 `09bbd00`、`8a5690a`、`046b4e9` 修复；第二轮指出用量补查把"凭据暂时拿不到"当成永久失败，由 `4f6e0c5` 修复；第三轮通过，两个小问题由 `19189a8` 修复。未修的条目记入 §15 第 14 条。

**仍未覆盖**：内容审核拦截的真实样本（没有刻意触发，分类依据是两家的错误码文档）；方舟"任务列表找回 `unconfirmed` 提交"的完整真实路径（在线测试的免费档会读一次真实任务列表）；`generic-openai-videos` / Sora（没有 key）。

**在线测试（commit `d574c94`、`8117d90`）**：`test/live.test.ts`。`pnpm test` / `pnpm check` **根本不收集它**（`vitest.config.ts` 排除），只能用 `pnpm test:live`（`vitest.live.config.ts`）跑；只有 `VIDEO_FORGE_LIVE` 等于 `free` 或 `paid` 才开启，开启了却一个 key 都没有会直接失败。key 只从环境变量读，不读 DSH 的凭据文件。免费档的方舟提交若意外被接受，测试会立即删除该任务并在报错里写出任务 id；付费档会打印任务 id。

```
VIDEO_FORGE_LIVE=free ARK_API_KEY=… MINIMAX_API_KEY=… pnpm test:live   # 不产生计费任务
VIDEO_FORGE_LIVE=paid ARK_API_KEY=… MINIMAX_API_KEY=… pnpm test:live   # 另加每家一条最便宜的生成
```

- `free`：方舟用不存在的图片 URL 提交，应在提交时 400 `InvalidParameter` 拒绝、不建任务；读一次方舟任务列表（找回 `unconfirmed` 提交依赖它）；MiniMax 查询一个不存在的任务，确认 key 与端点可用。
- `paid`：方舟 480p 4 秒（默认模型下必须正好 40594 token）、MiniMax 480P 5 秒（必须报告 5 秒、没有 token），轮询到结束并下载。可用 `VIDEO_FORGE_LIVE_ARK_MODEL` / `VIDEO_FORGE_LIVE_MINIMAX_MODEL` 换成账号已开通的模型。

**首次运行（2026-10-15，用户在自己的 shell 里导出 key 运行）**：

| 档 | 结果 |
|---|---|
| `free` | 4 通过、2 跳过（付费项），约 1 秒。方舟无效图片 URL 在提交时 400 `InvalidParameter`；**方舟任务列表第一次用真实 key 读取成功**（找回 `unconfirmed` 提交依赖它）；MiniMax 查询不存在的任务未报鉴权错误 |
| `paid` | 6 全部通过，约 102 秒。方舟 `cgt-20261015161207-x9jhw`（`2.0-fast`）88 秒完成，用量再次正好 40594 token；MiniMax `452603890753840`（`H3-Max`）12 秒完成，用量 5 秒。两者都**不带 key** 从各自 CDN 下载成功 |

计费以账单为准：本次方舟 1 条（40594 token）、MiniMax 1 条（5 秒）。

**下载不再把 key 发给别的域名（commit `8117d90`）**：此前下载产物时总带着 `Authorization: Bearer <key>`，对中转站给出的第三方预签名地址（如 S3）等于把 key 交给了别人，S3 还会因此拒绝请求。现在只有产物地址与 API 同源时才带 key（OpenAI 形状的 `/content` 回落属于这种）。方舟 TOS 与 MiniMax OSS 都是签名 URL、不同源，今后下载不带 key——**已用真实下载验证**：把 A6（方舟）与 M5（MiniMax）的行改成"孤儿、无产物"并挪走文件，用新构建重启，开机对账不带 key 从两家 CDN 重新下载，sha256 与原文件逐字节一致。

**收尾**：实例用 `kill` 停止，`lsof` 与 `pgrep` 复核端口释放、无遗留进程；用户的 3080 实例全程未被触碰。

## 14. 里程碑

- **M0 协议探针（先做）**：用 `fixtures/` 假 provider 钉死两家协议（`generic-openai-videos` / `ark-seedance`）的提交、查询、终态、失败、取消五种响应形状；**同时验证 `ctx.jobs` 承载 provider 侧轮询**这一无前例的设计原语——若不合适，退化为 iris 式自管任务存储（台账独立存在，退化成本低）。有真 key 时补打一次真实 Seedance 出片，钉死真实响应与耗时。
- **M1 骨架（2026-10-13 完成，见 §13 实测表）**：包 + manifest + 4 个工具 + 台账 + 两家协议 + `$DSH_HOME` 产物 + 自建路由（Range/206）+ 播放卡片，81 例测试 + 隔离实例端到端。**未做**：`shell.overlay` 工作台浮层与 `settings.section` 设置卡片（原属 M2）、会话附件 id 素材（§4 说明）、真实在线 key 验证。
- **M2 面板与配置（2026-10-13 完成，见 §13 实测表）**：工作台页（`main` + `sidebar.panellist`）、环境 badge（`shell.overlay`）、配置卡（`plugins.bundle.config` 主位 + `settings.plugins.tab` 回退）、面板 API 族 + 信任门、双语文案、114 例测试。**密钥写入**：走官方 `remote.credentials`（见 §5），卡片里可直接设/清；**未做**：会话附件 id 素材（§4）、真实在线 key 的端到端验证。
- **M2.1 配置界面（2026-10-14 完成，见 §8.1 / §13 实测表）**：供应商改为**预设目录 + 行编辑器**（可加多个、id 自动去重），协议/默认供应商/默认模型改成选项，能力字段进表单，JSON 降级为高级视图；新增 `provider-presets.ts`（纯数据 + 读写/校验），`SUPPORTED_PROTOCOLS` 收成单一声明；客户端校验带行号、JSON 视图同一套校验。测试 120 → **161 例**，并在真浏览器里走通"加供应商 → 保存 → 宿主视图出现两个 provider"与"缺 Base URL 被拦下"。**仍未做**：会话附件 id 素材、真实在线 key 端到端、`conversation.view` 任务 tab。
> **2026-10-15 重排**：以下 M2.5–M6 取代原计划的"M3 协议扩展（可灵/Veo + 成本门控）"与"M4 收口"。可灵/Veo 后移；成本门控拆成"成本可见性"（进 M4）与"预算闸门"（低优先级，暂不做）；原 M4 收口并入 M5。

- **M2.5 真实通道与台账加固（2026-10-15 基本完成，见 §13 末的实测表）**：
  - 环境按 §13 的纪律：隔离实例、npm 实包、影子副本。**key 由用户自己在隔离实例里填写**，不经过对话。
  - 花最少的钱：方舟用 `2.0-fast` 或 `2.0-mini`，480p、4 秒；MiniMax 用 `H3-Max`，480P、5 秒。
  - 每家跑：文生视频、首帧图生视频、首尾帧、故意传错参数、运行中重启实例看对账能否接上；方舟另测排队中取消（MiniMax 没有取消接口）。
  - 要钉死的事实：真实响应体（脱敏）、有没有进度字段、各阶段耗时、产物 URL 时效、错误体结构、**被审核拦截时的形状以及是否计费**、方舟 token 公式（§16.5）。结果回写 §7.1 与 §13。
  - 台账开始保存供应商用量；没结算用量的任务在 7 天内补查（§16.5）；审核拦截单独归类（§16.7）。
  - ~~**先写意图再提交**~~（§16.7）：**已完成**（2026-10-15，commit `1f9321c`，细节见 §6；测试 161 → 197 例）。M2.5 里用真实方舟 key 补一次"列表接口找回"的实测。
  - fixture 改成按录制的真实响应回放（**已完成**，`c1180dd`）；另加一个"有 key 才跑、没 key 自动跳过"的在线测试（**未做**）。
  - **已完成**：真实通道两家跑通；用量入台账与 7 天补查（`098be28`）；报错保留供应商原话（`fee00e2`）；重启对账等凭据服务、孤儿自动重试（`4e82796`）；token 公式确认；审查后续修复（`09bbd00`、`8a5690a`、`046b4e9`、`4f6e0c5`、`19189a8`），测试 197 → 229 例。
  - **收尾（2026-10-15）**：审核拦截单独归类并拒绝重发（`6fa2794`）；"有 key 才跑"的在线测试（`d574c94`）；核实 `1.0-pro-250528` 为官方"即将下线"，预设标注 retiring（`f888d26`）。
  - 在线测试 `free` 与 `paid` 两档都已由用户实跑通过（见 §13 末）。
  - **剩余**：审核拦截的真实样本（没有刻意触发）。
- **M3 工作区即项目（2026-10-16 完成，见 §17.6–§17.11）**（§16.2 / §16.4）：清单与目录映射；`renders/` 版本目录与宿主统一分配版本号；说明文件；角色登记；工具改成 3 个（`shot` / `from` / `characters`、工作区相对路径）；删除工作台页与面板 `generate`；聊天卡片显示实时进度并能取消；修掉"重启后进程内盯守不唤醒模型"；工作区写入的连带问题（`ctx.fs`、权限档位、文件被移动、符号链接）。会改工具 schema，所以放在发布之前。
- **M4 skill、指导与成本可见性（2026-10-16 完成，见 §18）**（§16.3 / §16.5 / §16.6）：5 个 skill 经 `ctx.skills` 提供方注册（可选依赖）；`video-guide` 及其一致性测试；`video_status` 的花费汇总与事前估算；预设价格表；模型自检（交付前读方舟尾帧对照提示词）作为 `video-iterate` 的指导。
- **M5 发布**：仓库与目录改名为 `dsh-video-forge`、加 git remote、GitHub Actions 跑 `pnpm check`、npm trusted publishing / OIDC、README 双语、市场收录（`capabilities` + `locale` + `icon`）。
- **M6 内容片段重构**（§16.8）：**单独一次改造，不与 M3 合并**（2026-10-15 决定）。之后接 Seedance 2.x 的参考视频/音频、编辑/延长、样片模式，以及 MiniMax 尚未接的扩展项。
- **之后**：可灵（AK/SK → JWT）→（可选）Veo（默认关闭）。
- **低优先级 / 待办**：预算闸门（2026-10-15 决定暂不做）、本地 ffmpeg 的**通用化**（能力已随教学路线落地，见 §16.8；未决的只剩「要不要让 `video_generate` 这条路也用它」）、`conversation.view` 任务 tab（聊天卡片已承担大部分职责，待重新评估）。

## 15. 未决与风险

1. **`ctx.jobs` 的作用域围栏**：M0 已落地（§6），job 只能在有 agent 的上下文里启动。~~重启后由进程内定时器接管的任务不会唤醒模型~~：M3.5 已解决（§17.10）——接手的任务结束时，插件经 `sessionController.resolveAgent` + `followup`/`inject` 通知所属会话。未在真实会话上实测唤醒（会产生付费的模型调用）。
2. **在线通道的形态差异**：`generic-openai-videos` 假设"提交返回 id → 轮询查询 → 返回下载 URL"，但中转站普遍不保证这套形状（字段名、嵌套层级、是否同步阻塞各不相同），所以端点与字段必须 dot-path 可配。M2.5 会用真实 key 复核方舟与 MiniMax；中转站与 Sora 仍然没有 key，只有 fixture 证据。
3. **成本与限流**：每次生成都是付费调用，且可能触发并发/配额限制。金额只是用量乘以价格表的估算，价格表会过期，真实账单只在供应商控制台。预算闸门暂不做，所以防止模型连续花钱只能靠 `maxConcurrent`、去重窗口、"只查不重提"与 DSH 自身的审批。
4. **云供应商合规**：Veo 那条路有 ToS/封号风险；可灵官方通道更干净。方舟与 MiniMax 不涉及此风险。
5. ~~**npm 包名与原占位名的冲突**~~：已定，仓库与目录改名为 `dsh-video-forge`（M5）。
6. **上游 API 预稳定**：`engines.dsh` 与 peer 需随上游巡检更新（四级证据链见 §13）。
7. **提交响应丢失导致重复扣费**（2026-10-15 发现）：已修复（§6、§16.7）。遗留风险：MiniMax 与 `generic-openai-videos` 没有任务列表接口，`unconfirmed` 的提交只能如实告诉用户"可能已扣费"；方舟的列表找回只按模型与时间匹配，有歧义时宁可不接管，也还没用真实 key 验证过。
8. ~~**方舟 token 公式是反推的**~~：2026-10-15 用真实任务确认（864×496×97÷1024 = 40594，§7.1）。仍未被官方文字写明，换分辨率或时长时值得再抽查一次。
9. **预设模型目录会过期**：模型 id 带日期，插件只有 API Key、拿不到在线目录。供应商报"模型不存在"时要不要在卡片上提示更新插件或改 id，尚未决定。2026-10-15 已出现第一个疑似例子：`doubao-seedance-1-0-pro-250528` 返回 `InvalidEndpointOrModel.NotFound`。现在报错会带上供应商原话，至少用户能看懂。
10. **skill 依赖宿主组合**：默认 CLI 组合挂了 `dsh-skill` 与 `dsh-tool-skill`，但不能假设所有组合都有。`skills` 做成可选依赖，工具在没有 skill 时也必须能正确工作。
11. ~~**插件写工作区的接口未核实**~~：M3 调研与实施已定（§17.1、§17.7）：读与小文本写走 `ctx.fs`（写入按会话策略由宿主拦截），视频用 Node `fs` 在同样的检查之后写；SSH 远程工作区在提交前拒绝。
12. ~~**拖进对话的文件会不会落到工作区，未知**~~：不会落到工作区（§17.1），存在 `$DSH_HOME/attachments`；模型拿到的是无扩展名的路径，插件按文件头识别格式后直接当素材读（M3.1，已用真实 agent 验证）。会话附件 id 不做（§17.5）。
13. **网络不稳**：本机 Node 直连方舟偶发 `ETIMEDOUT`。盯守能扛住查询失败；但启动对账若刚好遇上，任务会先被标 `orphaned`，要等 5 分钟后的重试才恢复。
14. **审查记录的已知风险（2026-10-15，暂不修）**：
    - ~~新实例的 `watching` 表是空的，会给旧实例还在盯的任务再起一个盯守~~：M3.1 起盯守表、台账（M3.1）和 job 表（M3.5）都按台账文件在进程内共享，已修复。插件卸载时仍不会中止进行中的对账与盯守。
    - 两个进程共用同一个 `DSH_HOME` 不安全（整份写盘）。
    - `unconfirmed` 行只在开机时尝试找回，进程运行期间不重试。
    - `orphaned` 不计入并发数：一条失联但仍在供应商那边跑的任务不占名额，突发提交可能超过供应商的并发限制（最坏是被拒，不会多扣费）。反过来计入的话，一条永远解决不了的孤儿会挡住所有提交。
    - 极少见的时序：任务运行器调用了 `run` 之后才抛错，会出现 job 盯守加进程内兜底两个盯守。
    - `video_cancel` 与定时重试之间有几个微任务的竞态，最多多查几次，不扣费。
    - 过期的用量写成 `unknown` 时逐行写盘、孤儿原因按全文比较，首次升级时会多写几次盘。
    - 中转站若把产物放在**另一个需要鉴权的域名**上（如 `files.gw.example` 与 `api.gw.example`），下载不再带 key 后会一直 401，任务停在 `orphaned`。需要时再加每个供应商的 `artifactAuth: 'same-origin' | 'always' | 'never'` 配置（默认 same-origin）。
    - 在线测试只检查"至少有一个 key"，只给了一家的 key 时另一家会被静默跳过。
15. **接受的取消之后 `tool-jobs` 是否还会唤醒会话（未决，2026-10-16 whole-M3 审查的开放问题）**：`video_cancel` 被接受后，插件把任务标 `quiet`（§17.10），本意是调用方已拿到结果、不再唤醒。但取消最终要经 job 的 `run` 返回 `{status:'killed'}`；`tool-jobs` 对这种情况是静默还是照常通报，以及插件被 cordis 重新加载时旧实例的 jobs 以 `teardown`（会通报，正确）还是 `kill`（会静默）结算，都需要 DSH 源码才能定。它决定"接受的取消后 quiet"与"teardown 不是 kill"两条规则是否端到端成立；未在真实实例实测（那会触发付费的模型调用）。

## 16. 目标设计（2026-10-15 规划讨论）

本节记录 2026-10-15 规划讨论的结论。它是目标，不是已实现的状态；实施时把落地的部分回写到 §4–§9，并在这里注明。

### 16.1 定位与使用形态

插件**以模型工具为主**。DSH 的对话总是开在某个工作区里，所以用户在这个工作区的对话里就能走完整个视频工作流，不需要单独的页面。

| 使用形态 | 例子 | 范围 |
|---|---|---|
| 一句话出片 | "做一个 5 秒的海边日落" | ✅ |
| 拖素材让它动起来 | "让 materials/cat.png 里的猫转头看镜头" | ✅（附件见 §15 第 12 条） |
| 迭代与续拍 | "镜头 3 再亮一点""接着上一段往下拍" | ✅ |
| 嵌在更大的任务里 | 做网页或 PPT 时生成一段视频素材 | ✅（产物本来就在工作区） |
| 问花了多少钱 | "这个项目的视频一共花了多少？" | ✅（§16.5） |
| 按分镜批量生成 | "把 shots.yaml 里的镜头全部生成" | ❌ 一次一个镜头 |
| 拼接成片 | "把这几段接成一个片子" | ❌ `video_generate` 不提供；教学路线能拼，见 §16.8 |

### 16.2 工作区即项目

```
<workspace>/
  video-project.yaml          # 清单：默认模型、画幅、分辨率、项目风格提示词、角色、目录映射
  script/                     # 剧本
  storyboard/shots.yaml       # 分镜：镜头 id、描述、时长、引用的素材（参考文本，不批量生成）
  materials/                  # 角色、场景参考图，音频
  renders/<shot>/v001.mp4     # 产物，按镜头分目录、按版本编号
  renders/<shot>/v001.json    # 说明文件
  .dsh-video/                 # 插件自己的缓存
```

- **默认布局 + 清单映射**（P10）：上面是默认布局；已有项目可以在 `video-project.yaml` 里把各类内容映射到自己的目录，不必改结构。
- **插件只写 `renders/` 和 `.dsh-video/`**，从不移动或改写用户自己的文件。
- **倾向（未定）**：没有清单时按默认布局工作，第一次产出时写一份清单；`renders/` 里放一个只含 `*` 的 `.gitignore`，不碰用户根目录的 `.gitignore`，想把产物提交进 git（比如用 LFS）的人删掉它即可。
- **台账仍放全局**（`$DSH_HOME`），增加 `workspace` 和 `shot` 字段。原因：重启对账发生在 `apply()` 里，那时没有任何会话，插件不知道该去哪些工作区找台账；台账跟着工作区走就做不了重启恢复。
- **工作区根目录**：工具执行上下文里有 `exec.agent.session.header.cwd`；现在 `src/operations.ts` 里把 `workspaceRoot` 写死成了 `null`，M3 要接上。

**说明文件**：每个产物旁边放一份同名 `.json`，记录提示词、模型、参数、素材摘要、派生自哪个版本（`from`）、供应商任务 id、用量与估算花费。台账在全局，项目拷到别的机器上历史就丢了，有了说明文件，项目自己就能说清每个产物的来历；模型用通用的 read 工具就能翻历史；视频不进 git 时，这些小文件也可以提交。

**角色登记**：清单里声明角色，例如 `alice: { refs: [materials/alice/*.png], description: … }`。`video_generate` 接受 `characters: ['alice']`，由工具确定性地展开成参考图与描述，角色一致性不再取决于模型每次是否记得带上同样的参考图。

**产物进工作区带来的连带问题**（M3 一并解决）：

| 问题 | 处理 |
|---|---|
| 工作区可能在远程或沙箱里 | 通过 DSH 的 `ctx.fs` 写入，而不是直接用 Node `fs`（插件能否使用待核实，§15 第 11 条） |
| 会话权限档位（`read-only` / `workspace-write` / `danger-full-access`） | 尊重用户选的档位，只读会话里不往工作区写 |
| 用户会删除、移动、改名文件 | 旧会话的卡片显示"文件已移动或删除"，而不是坏掉的播放器 |
| `renders/` 里的文件被换成符号链接 | 媒体路由打开前确认真实路径仍在工作区内，否则拒绝 |
| 同一工作区开多个对话，同时给同一镜头出新版本 | 版本号由宿主原子分配，不由模型或客户端决定 |

### 16.3 工具与 skill 的分工

**原则**：工具只管宿主必须强制保证的事——花钱、密钥、去重、台账、盯守、产物写到哪里；判断与工作流交给 skill，再配合 DSH 已有的 read / write / edit 等通用文件工具。**工具不能依赖模型加载过 skill**：模型很可能不加载 skill 就直接调工具，所以工具自己读清单、自己算产物路径，工具描述里写全最基本的用法。skill 负责"做得好"，工具负责"做得对"。

| 工具 | 为什么必须是工具 |
|---|---|
| `video_generate` | 付费、密钥、去重指纹、台账、job 盯守。新增 `shot`、`from`（用上一版本的尾帧续拍）、`characters`；素材用工作区相对路径；自己读清单决定产物位置 |
| `video_status` | 超时或重启后的唯一入口。不带参数时还返回可用模型与能力、配置状态（供应商、key 是否已设置、当前工作区有没有清单）、没结算的任务；另支持花费汇总与事前估算（§16.5） |
| `video_cancel` | 让供应商停止计费，与 `job_kill`（只停止盯守）语义不同 |

`video_export` 删除。

| skill | 内容 | 调用方 |
|---|---|---|
| `video-project` | 工作区布局、清单怎么建怎么读、目录映射、`renders/` 版本约定；建项目时模型直接用 write 工具，不需要专门的 init 工具 | 模型 + `/video-project` |
| `video-prompting` | 视频提示词与镜头语言、运镜、时长与画幅的选择、各家供应商的写法差异；目标模型是 MiniMax H3 时按官方格式改写，细目在 `assets/skills/prompting/minimax-h3.md`（按模型拆的参考文档，正文不常驻上下文） | 模型 + `/video-prompting` |
| `video-storyboard` | 剧本怎么拆成分镜、`shots.yaml` 的格式 | 模型 + `/video-storyboard` |
| `video-iterate` | 什么时候出新版本、什么时候用 `from` 续拍、怎样用参考图和角色登记保持一致 | 模型 |
| `video-guide` | 使用指导（§16.6） | 模型 + `/video-guide` |

实现要点：

- 注册方式与 DSH 自带的 `dsh-skill-badge`、`dsh-skill-office` 相同：`ctx.skills.registerProvider(...)`。**`skills` 做成可选依赖**，没有 skill 注册表的组合里插件照样能用。
- 会话目录里只显示 skill 的名字与描述，正文由模型按需用 `skill` 工具加载，平时不占上下文。
- 工作区的 `.dsh/skills/<name>/SKILL.md`（rank 100）会覆盖插件自带的同名 skill（rank 600）。但覆盖是整份替换，用户一改就丢掉了插件后续对 skill 的更新，所以**项目风格放在清单里**，不鼓励靠覆盖 skill 来改风格。
- 按模型拆参考文档（2026-11-17）：`assets/skills/prompting/<model>.md` 放单个模型的原生格式规范，`video-prompting` 只保留通用结构 + 一张路由表，指向该读哪份。参考文档不进 skill 列表，模型按需用 read 打开，不占常驻上下文。代价是测试要递归扫描子目录（`test/guide-consistency.test.ts` 已改），收益是不用把每家的格式塞进一份正文。
- 一开始考虑过让 `video-prompting` 按当前配置动态生成正文（提供方的 `get()` 每次都会重新生成），只放用户实际配了的供应商的写法。没走：换模型要让正文重算，多出来的状态和测试比省下的上下文更贵。

### 16.4 聊天卡片是唯一的工作界面

- 删除工作台页（`main` + `sidebar.panellist`）与面板 API 的 `generate`。
- 聊天卡片要能**实时显示进度**并**直接取消**。面板 API 保留 `overview`、`cancel`、`media`，信任门不变。
- 配置卡保留（填 key 需要它）；右下角 badge 保留。
- **修掉重启后不唤醒模型的缺口**（§15 第 1 条）：现在对话是唯一的界面，任务在重启后完成却没人知道，等于丢了。
- **M5 补一个只读的看片面板**（§19）：卡片会被折叠进过程，"看片"需要一个常驻位置。面板不提交、不写也不删文件，所以"工作界面是对话"这条不变。

### 16.5 成本可见性

两家接口都返回用量，但都**不返回金额**；查账单或余额要 AK/SK 签名，插件只有推理用的 API Key。

| | 火山方舟 Seedance | MiniMax |
|---|---|---|
| 查询接口里的用量 | `usage.completion_tokens`，文档称"可作为计费对账依据"；`total_tokens` 等于它；Seedance 2.0 有最低用量，不足时按最低值返回与计费 | `usage.output_seconds`、`input_seconds`、`input_image_count`、`input_audio_seconds` 与折算出的 tokens；**只有成功的任务才返回**，失败时为 `{}` |
| 计费方式 | 按 token 计费，单价因模型而异，含视频输入与不含视频输入也不同 | 按秒计费，单价随分辨率不同 |

**三层数字，可信度不同**：

1. **用量（准确）**：供应商返回的 tokens 与秒数，存进台账（M2.5）。
2. **估算金额（推算）**：用量 × 价格表。预设带参考单价，并写明币种、取价日期与来源链接，用户可以在配置里改（P12）。网上能找到的价格都来自第三方，彼此还对不上，不能写死成权威数字。所有金额都标注"估算，以供应商账单为准"。
3. **实际账单（权威）**：只在供应商控制台里能看到。插件要如实告诉用户这一点。

**在对话里怎么用**：用户问"这个项目花了多少钱"，模型调 `video_status`（花费汇总参数，范围可以是工作区或全部、可以限定起始日期），返回按供应商、模型、镜头分组的任务数、用量合计、估算金额、价格表日期，并列出用量未知的任务。

**事前估算只在被问时给**（P12），不在每次生成时主动显示。估算放在只读的 `video_status` 里，**不给 `video_generate` 加"只估算不提交"的开关**：付费工具上挂这种开关，模型一旦漏写参数就会真的提交。方舟按 token 公式估算，MiniMax 按秒数乘单价。

**方舟 token 公式（已用真实任务确认）**：文档例子中 5 秒 720p 消耗 108900 tokens，等于 `1280 × 720 × 121 ÷ 1024`；2026-10-15 的真实任务 480p 4 秒输出 864×496、97 帧，`864 × 496 × 97 ÷ 1024` 向下取整正好是返回的 40594。即"宽 × 高 × 帧数 ÷ 1024"，帧数 = 秒数 × 24 + 1。注意 480p 16:9 的实际分辨率是 864×496，估算时要用实际分辨率。

**没盯完的任务也在花钱**：`job_kill` 只是停止盯守，供应商那边照样跑、照样计费，孤儿任务也一样。用量要等任务结束后查询才拿得到，而**两家的查询接口都只保留 7 天**。所以台账规定：每个没结算用量的任务都要在 7 天内补查一次，不管有没有人盯着；过期还没查到的标成"用量未知"，**不按 0 计**。

**预算闸门**（单次或每日上限、超额审批）2026-10-15 决定暂不做，优先级很低。

**价格来源（2026-10-21 决定，修订 P12）**：预设单价不再是手写两行，而是归一化 LiteLLM 价格库的产物，见 §21。

### 16.6 使用指导

用户问"怎么用这个插件"时，由 `video-guide` skill 提供指导，不让模型临场发挥：模型只看得到工具描述，会提到已删除的功能、漏掉"先配 key"、或承诺做不到的事。

- **静态部分（skill）**：三步上手（在 侧栏 → 插件 → Video Forge 配好供应商与 key → 在项目工作区里开对话 → 直接说想要什么）；每种使用形态一两句示例话术；明确做不到的事；注意事项（每次都付费、金额是估算、超时后查状态不要重提、产物在 `renders/`、设置在清单里）。
- **动态部分（工具）**：不带参数的 `video_status` 返回当前状态。两者结合，回答能对上用户的处境。
- **skill 规定回答方式**：先诊断状态，再给最多三条下一步，详细内容等用户追问再展开；用户问哪一块只讲哪一块；用用户的语言回答，skill 正文只维护一份。
- **从不主动引导**：用户不问就不给，配置卡里不放新手横幅，系统提示词里也不提 `/video-guide`。但**工具调用失败时，报错仍要写清楚怎么修**（例如没配供应商时指向插件配置页），这是对失败操作的回应，不算主动引导。
- **防止指导过期**：加测试——指导里提到的工具名与参数必须真实存在，已删除的名字（`video_export`、"视频工坊"）不能出现。

### 16.7 提交与失败的稳健性

**先写意图再提交**：现有实现（`src/operations.ts`）先调用供应商的提交接口，成功后才写台账。只要请求已被供应商接受、但响应丢了（超时、网络断开、本次调用被取消——`options.signal` 会传进 submit），或者进程在两步之间退出，供应商就已经建了付费任务，台账里却没有，去重也拦不住下一次提交。修法：

- 提交前先写一条带指纹的 `submitting` 记录；成功后补上供应商任务 id；明确失败（供应商返回了错误体，或请求没发出去）标为 `failed`（`not_submitted`，不拦重试）；结果说不清的标成 `unconfirmed`，并且继续拦住同一指纹的重复提交。
- 请求一旦发出，就不再响应本次调用的取消信号。
- `unconfirmed` 的任务要去对账：方舟用任务列表接口（7 天窗口）按模型与时间找回，有歧义就不接管；MiniMax 与 `generic-openai-videos` 没有列表接口，只能如实告诉用户"可能已扣费"。不自动重新提交。
- **已完成**（2026-10-15，commit `1f9321c`），完整规则见 §6。

**审核拦截单独归类（已实现，commit `6fa2794`）**：国内供应商会因内容审核拒绝提示词或图片。`moderationOf(protocol, code)` 按两家错误码文档识别（方舟见 §7.1；MiniMax `1026`/`1027`；OpenAI 兼容网关的错误码里带 `moderation` / `content_policy` 时记为未知侧），在任务错误上记 `moderation: 'input' | 'output' | 'unknown'`，提交时被拒（方舟输入审核走 400；MiniMax 以 HTTP 200 + 非零 `base_resp` 拒绝时也按明确拒绝处理，不再误记成"可能已扣费"）与任务中失败（输出审核）都会打上。错误码按文档里的完整形式锚定匹配，只是"包含这些字样"的其他错误码不算。**输入侧被拒的同一请求（同一指纹）不再发送**——不受去重时间窗限制，报错让模型改提示词或素材；改过的请求是新请求，照常放行。**输出侧只受普通去重窗口约束**：输出审核判的是一次随机采样，重新生成可能就过了（代价是可能再计费一次）。已知缺口：指纹不对提示词做空白归一化，模型加个空格就算新请求；URL 素材只按 URL 算指纹，同一 URL 换了内容仍会被拦。`video_status` 输出 `moderation` 字段。教模型怎么改写留给 M4 的 `video-prompting` / `video-iterate`。被拦的请求是否计费：两家文档都没写，插件只记录供应商报告的用量；目前没有真实样本，因为验证时没有刻意去触发审核。

**模型自检**：模型看不了视频，但能看图。方舟的 `return_last_frame` 能免费拿到一帧（有了 ffmpeg 还能抽更多关键帧），模型交付前对照提示词检查一遍，比如角色对不对、画面是不是崩了。这一帧也是 `from` 续拍的输入。

### 16.8 待办与未决

- **本地 ffmpeg（2026-11-20 已被教学路线绕开，通用能力仍未决）**：原判它会推翻两条已定的事——"不做拼接"的非目标，以及插件不声明 `shell` 能力（P5 当时整条撤掉了 ffmpeg）。落地时这两条都没有被正式推翻，而是被**放在教学路线之内**：`src/teach/ffmpeg.ts`、`manim.ts`、`probe.ts` 直接用 `node:child_process` 的 `spawn` 起 ffmpeg 与 python，`inject` 表里没有加 `subprocess`（§23 原本写的宿主 `ctx.subprocess` 那条路没走），`video_generate` 那条路依旧不拼接、不碰本地媒体。所以现状分两半：**已经有能力**的是 CFR 编码、拼接、混音、`ffprobe` 探测时长与尺寸（教学路线在用）；**仍未决**的是要不要把这份能力提到通用路线（`video_generate` 的拼接、`from` 续拍的尾帧截取、模型自检抽帧、缩略图）。真要做，得把 `node:child_process` 换成宿主的 `ctx.subprocess`，并重新评估市场能力声明。按价值排序，最值得先做的是给不返回尾帧的供应商（如 MiniMax）截尾帧，它直接决定 `from` 续拍能不能用。
- **内容片段重构（M6，单独一次改造）**：`VideoMode = t2v | i2v | flf2v | s2v` 是四选一的枚举，装不下 Seedance 2.x 与 MiniMax 还没接的能力（参考视频、参考音频、编辑/延长、样片、仅尾帧）。两家的 `content[]` 已经是同一个形状，所以改成 `parts: [{ type: 'text' | 'image' | 'video' | 'audio', role, source }]`，mode 从 parts 推导、只用于校验，能力矩阵改成"模型接受哪些 role 的组合"。会动到工具 schema、台账里的 `params`、去重指纹与卡片。**不与 M3 合并**。
- **预算闸门**：暂不做（§16.5）。
- **可灵 / Veo**：排在 M6 之后；Veo 默认关闭。
- **预设模型目录过期提示**：未决（§15 第 9 条）。
- **客户端拆分**：`settings-card.tsx`（约 700 行）与 `providers-editor.tsx`（约 630 行）在膨胀，下一轮改配置卡之前先拆。
- **`conversation.view` 任务 tab**：聊天卡片已承担大部分职责，待重新评估。

## 17. M3 实施计划（2026-10-15 草案）

本节是 M3"工作区即项目"的实施计划，依据是 2026-10-15 对 DSH 0.2.0-rc.2 源码（`deepseek-harness`，提交 `639ed01539`）的四项调研。每条结论都附了源码出处，关键几条已人工复核。

### 17.1 调研结论

| 问题 | 结论 | 出处 |
|---|---|---|
| `ctx.fs` 能不能写视频 | **不能**。写操作只有 `writeText` / `editText`（UTF-8 文本，原子写、自动建父目录）；没有二进制写、mkdir、rename、删除；README 写明"二进制安全的写入仍在推迟"。读可以：`readBytes`（必须给上限）、`readByteRange`。服务全局唯一，每次调用自己传 `cwd`；默认组合挂的是 `fs-sandbox`（按会话权限档位围住写入） | `packages/fs/fs/src/index.ts:266,287`；`packages/fs/fs/README.md:114`；`packages/bundle/base/cordis.patch.yml:516-519` |
| 会话权限档位 | 三档 `read-only` / `workspace-write` / `danger-full-access`，按会话记在会话日志里，**会话中途可以变**。插件**不会被自动约束**：没有"我会写文件"的声明字段，`package.json` 的 `capabilities` 宿主根本不读；内置工具都是自己调 `ctx.sandboxPolicy.resolve({ session })` 再交给 `ctx.fs` 执行。插件代码在进程内运行，不受沙箱约束，所以要自己判断 | `packages/sandbox/sandbox/src/index.ts:30`；`packages/sandbox/sandbox-policy/src/index.ts:164-171`；`packages/fs/tool-fs/src/write.ts:111-118` |
| 拖进对话的文件 | **不会落到工作区**，存在 `$DSH_HOME/attachments/v1`。图片存为**没有扩展名**的规范化副本（最多约 4.2 百万像素、会重新编码、GIF 只留第一帧），模型看到 `Normalized copy … "<路径>"`；其他文件（视频、音频…）保留原名，模型看到 `verbatim read-only copy saved at "<路径>"`。桌面版拖入非图片文件时插入的是 `@原始路径`。插件可以注入 `ctx.attachments`：拿会话历史里的完整引用调 `readImage` / `readFileStream` 读字节，但光凭 id 不行 | `packages/llm/llm/src/content.ts:66,157`；`packages/attachment/attachment-local/src/store.ts:51-54`；`packages/attachment/attachment/src/index.ts:53-263` |
| 聊天卡片实时刷新 | 卡片收到的数据在结果出来后就**冻结**，不会自己更新。合规做法：客户端用 `@deepseek-ai/dsh-client-store` 的 `createSnapshotStore` 自己维护数据，通过注册时的 `inject.keyedHooks` 按任务 id 交给卡片，卡片 `useEffect` 里调用注入的 `watch` / `cancel` 回调（`ui-jobs`、`ui-deliverables` 都是这个模式）。历史卡片每次加载页面都会重新挂载，**只对未结束的任务轮询** | `packages/client/ui-tool/src/client/contract/slots.ts:26-31`；`packages/client/ui-slots/src/index.ts:506-591`；`packages/client/web/src/platform.ts:8-14` |
| 重启后通知模型 | job 盯守结束时，`tool-jobs` 会自动通知所属会话并唤醒它。进程内盯守没有这个机制，要用 `ctx.sessionController.resolveAgent(sessionId)` 拿到（或恢复）会话的 agent，在 `ctx.agents.withoutInitiator` 里调 `agent.followup(消息)` 唤醒，再 `ctx.sessions.flush`。`dsh-schedule` 就是这么做的。`inject()` 不会唤醒空闲的 agent，所以不能用来唤醒；但对正忙的 agent，它会进入下一步要读的收件箱，M3.5 就是这么用的。job id 重启后会被复用，不能当持久标识 | `packages/schedule/schedule/src/runtime.ts:51,101-125`；`packages/api/session-controller/src/index.ts:219`；`packages/jobs/tool-jobs/src/index.ts:262-308` |

### 17.2 据此定下的做法

- **读工作区一律走 `ctx.fs`**：清单、素材都是。这样本地、沙箱、SSH 远程工作区都能用。素材改用 `readBytes`，上限 20 MB。
- **小文件写入走 `ctx.fs.writeText`**（说明文件 JSON、清单、`renders/.gitignore`），并传入会话的权限策略，由宿主按档位拦截。
- **视频文件只能用 Node `fs` 写**，所以插件自己做和宿主一样的检查：
  - 档位不是 `read-only`；
  - `workspace-write` 时，目标的真实路径必须在工作区根目录之内；
  - `ctx.fs.processPathFromHostPath(...)` 能映射回本机路径。SSH 远程工作区映射不回来，这时不写本机。

  先写同目录下的临时文件，再改名替换。
- **只读会话提交前就拒绝**（用户决定，见 17.5）：`video_generate` 提交前先查会话档位。`read-only`，或者是写不回本机的远程工作区（SSH），都直接拒绝，并说明原因，不花钱。组合里没挂 `sandboxPolicy` 时按不受限处理，这和宿主那种组合下自身的行为一致。
- **写入时再查一次**：提交时把会话 id、档位、工作区根目录记进台账；下载产物时会话还活着就重新查，取两者中更严的那个。如果提交之后用户把会话改成了只读，钱已经花了，产物不能丢，这时落 `$DSH_HOME`，并在结果和通知里写明原因。
- **拖入的素材**：
  - 必做：素材路径没有扩展名时，看文件头字节识别格式（PNG/JPEG/GIF/WebP，视频识别 MP4/MOV/WebM），这样模型直接传它看到的那个路径就能用。
  - 选做：支持附件 id。在 `exec.agent.session.deriveMessages()` 里找到完整引用，再交给 `ctx.attachments` 读取。
- **聊天卡片**：客户端维护一个按任务 id 的快照，引用计数式轮询 `/video-forge/api/overview?taskId=…`，取消走 `/video-forge/api/cancel`。以台账为准，不依赖 job id。
- **重启后的通知**：只有被开机对账或孤儿重试接管、并且最终结束的任务才通知（被模型 `job_kill` 的不通知，和 `tool-jobs` 的规则一致）。台账记 `notifiedAt` 防止重复。消息来源声明为插件自己的 `video-forge`（`form: 'notice'`），正文直接写结果和产物路径，因为这条路径上没有 `job_output` 可读。

### 17.3 分阶段

每个阶段单独提交，并经独立审查。

| 阶段 | 内容 | 完成标准 |
|---|---|---|
| **M3.1 基础**（**已完成**，见 17.6） | 台账行增加会话上下文（`sessionId`、`cwd`、提交时档位）；素材读取改走 `ctx.fs` 并识别无扩展名文件；`watching` 表改为进程级共享（顺带修 §15 第 14 条的重复盯守） | 单测；拖入图片的打印路径能作素材 |
| **M3.2 项目与产物**（**已完成**，见 17.7） | 解析清单（目录映射、默认参数、风格、角色）；产物落点规划（工作区或 `$DSH_HOME`，附原因）；`renders/<shot>/vNNN` 版本号不撞号地分配（实现为 `link(2)` 发布，见 17.7）；视频写入与包含检查；说明文件经 `ctx.fs.writeText` 写；媒体路由能播工作区文件（真实路径检查、文件被移走时给明确状态） | fixture 端到端：工作区、只读回退、符号链接逃逸被拒、版本号并发 |
| **M3.3 工具收敛**（**已完成**，见 17.8） | `video_generate` 加 `shot` / `from` / `characters`，素材用工作区相对路径；`video_status` 无参数时给出配置与可用模型状态；删除 `video_export`；`from` 走方舟 `return_last_frame` 取尾帧（MiniMax 不支持就明确拒绝） | 单测 + 在线测试 `paid` 档加一条带 `return_last_frame` 的方舟任务 |
| **M3.4 卡片与界面**（**已完成**，见 17.9） | 删除工作台页（`main` + `sidebar.panellist`）和面板的 `generate` / `export`；卡片显示实时进度、播放、取消；`overview` 支持按任务过滤 | jsdom 单测 + 隔离实例里用真浏览器看一遍卡片 |
| **M3.5 重启通知**（**已完成**，见 17.10） | `resolveAgent` + `followup`，台账 `notifiedAt`，声明消息来源类型 | 单测（假 agent）+ 隔离实例重启实测 |
| **M3.6 收尾** | 独立审查、回写 §4/§5/§9、更新 README | — |

### 17.4 默认做法（未单独询问）

- `renders/` 里放一个只含 `*` 的 `.gitignore`，和清单一起在首次产出时写入；想把产物提交进 git 的人删掉它即可。
- `from`（续拍）只在能拿到尾帧的协议上可用：方舟用 `return_last_frame`；MiniMax 明确拒绝。本地 ffmpeg 能力已随教学路线落地，但还没对 `video_generate` 开放，要用本地截尾帧得先做 §16.8 说的通用化。
- 附件 id、`sandbox_permissions` 式的一次性提权：都不在 M3 里做。

### 17.5 用户决定（2026-10-15）

| 问题 | 决定 |
|---|---|
| 清单格式 | **YAML**（`video-project.yaml`），为此引入运行时依赖 `yaml`（无二次依赖） |
| 工作区没有清单时 | **首次产出时写一份**清单（连同 `renders/.gitignore`），之后用户可改 |
| 会话只读或是远程工作区 | **提交前就拒绝**，不花钱；只有提交后档位才被收紧的情况才落 `$DSH_HOME` |
| 拖入素材的附件 id | **只做路径**：模型传它看到的路径，插件看文件头识别格式；附件 id 不在 M3 里做 |

### 17.6 M3.1 实施记录（2026-10-15）

commit `089536a`、`c3e1850`、`4c432ff` 及其后续可用性修复；测试 241 → 259 例；独立审查第三轮通过。

- **台账记录会话**：`VideoTask.session = { id, cwd, mode }`，在 `video_generate` 调用时从 `exec.agent` 与 `ctx.sandboxPolicy.resolve({ session })` 取得。`mode` 取值：
  - `null`：组合里没挂权限策略服务，即写入不受约束。
  - `'unknown'`：挂了权限策略，但它抛错或返回了不认识的档位。M3.2 把它当作最严格的情况处理，**绝不**当作不受限。

  台账读入时会清理或丢弃不合法的会话记录。
- **素材读取走 `ctx.fs`**：
  - 相对路径按会话工作区解析。
  - 扩展名不认识时读文件头识别格式。`ftyp` 只认视频品牌码，HEIC、AVIF、M4A 不算视频。
  - 文件系统抛出的错误统一转成模型看得懂的素材错误。
  - 指纹用规范化后的路径（相对路径按工作区解析，绝对路径做规范化，用工作区自己的路径语法），同一个文件换种写法也绕不过去重和审核拦截。
- **有会话的调用拿不到 `ctx.fs` 时拒绝**：SSH 文件系统服务只在连接存在时才有。这段空窗里退回读本机，可能把另一个文件上传并为它付费。本机读取只留给没有会话的调用（工作台）和测试。
- **台账和"正在盯守"表都是每个文件一份、进程内共享**（`sharedLedger`、`watchTableFor`，按规范化路径取键）。插件被 cordis 重新加载后，新旧实例共用一份内存文档、一把写锁、一张盯守表，不会重复盯守，也不会互相覆盖写入。
- **写入前必须读盘成功**：台账自己记录读盘状态。读盘成功之前（读成功、文件不存在、损坏文件已隔离这三种情况算成功），任何写入都会被拒绝，并说明"没有提交给供应商"，因此一个没读过或读失败的台账永远不会用空文档覆盖磁盘文件。`load()` / `ensureLoaded()` 是幂等的：正在读就返回同一个读取过程，读成功后不再重读（重读会丢掉之后的写入）。读失败后，下一次写入前会自动重试，偶发的 I/O 故障不会让插件一直无法记录。
- **真实宿主冒烟检查**：隔离实例的组合里确实挂了 `dsh-fs-sandbox`、`dsh-sandbox-policy`、`dsh-attachment-local`。三种素材错误（无扩展名的非媒体文件、不存在的文件、无会话的相对路径）都在提交前被拦下，没有产生任务。
- **真实 agent 验证**（2026-10-15；用户在隔离实例的 Models 页填入 DeepSeek key，模型为 DeepSeek-V41-Flash）。网页版的"添加工作区"需要桌面端的原生选择器，所以用的是隔离实例的默认工作区 `~/Documents/deepseek-harness/default-workspace`；这一阶段插件不写工作区，agent 也没有写文件。
  | 步骤 | 结果 |
  |---|---|
  | agent 调 `video_status` | ✅ 正常列出任务、用量 |
  | agent 用不存在的图片 URL 调 `video_generate`（方舟） | ✅ 提交时 400 被拒、未建任务；台账意图行 `v-20261015-0020` 记下 `session = { id: "session-cee82d1b-…", cwd: ".../default-workspace", mode: "workspace-write" }`；agent 拿到的报错带着供应商原话 |
  | 往对话里拖入一张图（页面内用画布生成 PNG，再派发真实的拖放事件），让 agent 用它做首帧（MiniMax H3-Max，480P，5 秒，**付费**） | ✅ 模型看到附件路径 `$DSH_HOME/attachments/v1/objects/fe/fe8a9b…`（无扩展名），先 `read_image` 确认、再原样传给 `video_generate`；插件经 `ctx.fs` 读取并靠文件头识别为 PNG，发出 `data:image/png;base64,…`；素材摘要正好等于附件 id `sha256:fe8a9b…`。任务 `v-20261015-0021` 约 10 秒成功、产物落盘、用量 5 秒 |
  | job 完成通知 | ✅ DSH 以"后台任务状态更新"唤醒 agent，它读了 `job_output` 并汇报。agent 还主动指出产物在工作区之外、交付前要导出——正是 M3.2 要解决的问题 |

  计费以账单为准：本次 MiniMax 1 条（5 秒）。
- **审查记录、暂不处理**：
  - 不展开 `~/`。
  - 可以读工作区以外的绝对路径。拖入的附件在 `$DSH_HOME` 里，所以必须允许；读取范围和内置 `read` 工具相同，区别在于字节会发给视频供应商。以后如果需要，可以只放行工作区和 `$DSH_HOME/attachments`，其他路径走审批。
  - 工作台的无会话提交在 SSH 空窗期仍会读本机（M3.4 删除工作台提交后随之消失）。
  - 进程内共享表不会回收不再使用的路径（换 profile 时会留下几个小对象）。

### 17.7 M3.2 实施记录（2026-10-15）

测试 259 → 289 例（新增 `test/workspace-project.test.ts`）；独立审查第二轮见文末。

- **清单**（`src/project.ts`）：经 `ctx.fs` 读工作区根目录的 `video-project.yaml`，用 `yaml` 包解析，上限 256 KiB。
  - 认这几项：`version: 1`、`defaults`（`provider`、`model`、`resolution`、`aspect_ratio`、`duration_seconds`）、`style`、`characters`（`refs`、`description`）、`paths`（`script`、`storyboard`、`materials`、`renders`、`cache`）。
  - 目录映射只接受工作区内的相对路径：绝对路径、盘符、`~`、`..` 都拒绝。符号链接在写入时另查。
  - 不认识的**顶层**键忽略（给以后的新版清单留余地）；`defaults`、`paths`、某个角色**里面**的未知键拒绝，因为那几乎都是拼错（`render:` 写成了 `renders:`），忽略它会把付费的视频放到用户没要的地方。解析不了的清单在**提交前**拒绝，报错带字段名和合法键。
  - 本阶段只用 `paths` 和 `defaults`：请求没给的参数由清单补上。`provider`/`model` 成对使用，只有请求两者都没给时才用清单的。供应商、模型或几何参数不合法时，报错会注明是哪项来自清单。`style` 和 `characters` 只解析不使用，留给 M3.3（和 `characters` 参数一起）。
- **提交前定产物落点**（`planDestination`，记进台账的 `destination`）：
  | 情况 | 处理 |
  |---|---|
  | 没有会话（工作台） | 落 `$DSH_HOME`，记原因 |
  | 档位 `read-only` 或 `unknown` | 拒绝，不提交、不花钱 |
  | 有会话但拿不到 `ctx.fs` | 拒绝 |
  | 工作区不在本机（`processPathFromHostPath` 映射不回来，或映射回来不是同一个文件夹；检查方法与宿主 `verifyDesktopPath` 相同） | 拒绝 |
  | 宿主的文件系统服务没有这两个方法（更老的 DSH） | 落 `$DSH_HOME`，记原因 |
  | 工作区文件夹已被删除或移走 | 拒绝（和“不在本机”分开报） |
  | `renders/<shot>` 路径上已有同名文件挡着、是指向不存在目标的符号链接、或最深的已存在目录不可写 | 拒绝 |
  | `workspace-write` 下 `renders/<shot>` 的真实路径（最深的已存在部分）在工作区外（符号链接逃逸） | 拒绝；`danger-full-access` 和没挂权限策略时放行 |
- **镜头名**：`GenerateInput.shot`，只允许字母、数字、`-`、`_`、`.`，不允许 `..`，默认 `untitled`。工具参数在 M3.3 才加，所以本阶段模型的产物都进 `renders/untitled/`。
- **交付**（`deliverArtifact`；watch 和开机对账两条下载路径都调用）：先照旧下载到 `$DSH_HOME`，再搬进工作区。
  - 台账里的会话记录读不懂（被丢掉）时，档位就是未知的，**不写工作区**，留在 `$DSH_HOME`。
  - 重新确定档位：会话还在内存里（`ctx.agents.get`）就按 `ctx.sandboxPolicy.resolve` 再查一次，和提交时记录的档位取更严的那个。变成 `read-only`/`unknown` 就留在 `$DSH_HOME`。
  - 视频用 Node `fs` 写（`ctx.fs` 只能写文本），权限按用户的 umask（`0666 & ~umask`）。先在目标目录里复制一份暂存文件，再用 `link(2)` 发布成 `vNNN.<ext>`：`link` 不会覆盖已有文件，名字被占就换下一个号，所以两个对话、甚至两个进程同时交付同一个镜头也不会撞号。不支持硬链接的文件系统（FAT/exFAT 外接盘、部分网络盘）退回“先用独占创建（`O_EXCL`）占住名字，再把暂存文件 rename 到自己的占位文件上”，同样不会覆盖别人的版本。一个号只要被任何扩展名的文件占了（另一个 take、它的说明文件）就跳过。`workspace-write` 下每次发布前都重查一遍包含关系。
  - 版本号要大于目录里所有 `vNNN.*`（包括用户手放的文件和孤立的 `.json`），也要大于台账里记过的同目录版本。所以用户删掉 v003 后，v003 不会被重新分配。
  - 说明文件 `vNNN.json` 经 `ctx.fs.writeText(createIfAbsent)` 按会话策略写入，宿主自己会拦截，也不会覆盖别的 take 的说明文件。内容见 §16.2（`from` 暂为 null，用量取结算结果，**不含金额**）。素材路径在工作区内的写成相对路径，在工作区外的只留文件名和摘要，不把用户的家目录结构带进可能提交的文件。工作区第一次产出时，再用 `createIfAbsent` 写 `video-project.yaml`（带注释的模板）和 `renders/.gitignore`（`*`）；用户这期间已经建了的就不动。
  - `$DSH_HOME` 里的下载副本要等台账记下交付结果**之后**才删（`discardStaging`），台账写失败时下载副本还在。**交付永不抛错**：任何一步失败都留在 `$DSH_HOME`，并在 `artifact.location.reason` 写明原因。钱已经花了，产物不能丢。
  - 台账的 `retention` 字节数只统计 `$DSH_HOME` 里的产物：交付进工作区的视频是用户的文件，不占插件的存储额度。
- **开机对账 / 孤儿重试的交付**：对账发现任务已经成功时，先在进程级共享的盯守表里占住这一行再下载，下载完放手。这样被 cordis 重新加载的新旧两个插件实例不会把同一个视频下载、交付两次。
- **模型看到的位置**：`describe()`、`video_generate` 的完成消息、`video_status` 新增的 `location` 字段，都写成"`renders/untitled/v001.mp4 in the workspace`"或"`<路径> (kept outside the workspace: <原因>)`"。`video_generate` 的工具描述写明了落点规则；`video_export` 的描述改成"只在产物留在工作区外时才需要"（M3.3 删除这个工具）。
- **媒体路由**：工作区产物先用 `O_NOFOLLOW` 打开文件，再要求三件事同时成立：真实路径仍等于写入时记录的路径；那个路径上的文件就是已打开的句柄（`dev`/`ino` 相同）；它是普通文件。打开时还带 `O_NONBLOCK`：有人把视频换成 FIFO 时，打开会立刻返回并按“不是普通文件”拒绝，而不是永远阻塞、占住宿主的线程池。不满足就返回 403，不跟随替换后的路径；权限之类的打开失败返回 500。文件不在了返回 410，正文是"moved or deleted"，供 M3.4 的卡片显示。`$DSH_HOME` 里的产物照旧（缺失返回 404）。
- **台账读入**：`destination` 读不懂时改记为 `$DSH_HOME` 并写明原因，不去猜一个工作区路径；`artifacts[].location` 读不懂就丢掉这个字段；缺 `path`/`token`/`bytes`/`mime` 的产物条目也丢掉；一个 `succeeded` 的行如果因此一个产物都不剩，就改成 `orphaned` 并写明原因，交给孤儿重试在 7 天查询窗口内重新取回，而不是悄悄忘掉这个付费视频。
- **审查记录、暂不处理**：
  - 发布视频到台账写入之间进程崩溃，重试会重新下载并交付成下一个版本，前一个版本留在工作区但台账里没有记录（不丢，只是多一份）。要根治得先记一条“正在交付到某路径”，留到以后。
  - 崩溃留下的隐藏暂存文件 `.…part` 不会自动清理。
  - `mkdir` 与复制暂存文件发生在最后一次包含检查之前，若期间有人把目录换成指向外面的符号链接，可能在工作区外短暂建出目录或暂存文件（视频本身不会发布到外面）。Node 没有 `openat`，这个窗口无法完全消除；宿主的 `fs-sandbox` 也接受同类残余风险。
  - 去重指纹不含 `shot`；`video_export` 不检查会话档位。两者都在 M3.3 处理（加 `shot` 参数、删除 `video_export`）。
  - “不可写目录”测试依赖 `chmod 0555`（以 root 运行时无效），FIFO 测试依赖 `mkfifo`（Windows 没有）；以后接 CI 时要加条件跳过。
- **独立审查**：第一轮 1 条 HIGH（无硬链接文件系统上的回退发布可能覆盖另一个付费视频）、5 条 MEDIUM 全部修复；第二轮通过，剩下的 LOW（回退 rename 失败留下空文件、对账未记账时也删下载副本、`$DSH_HOME` 打开时句柄泄漏、孤儿提示语不准）随后顺手修掉。

### 17.8 M3.3 实施记录（2026-10-16）

测试 289 → 306 例（新增 `test/compose.test.ts`，`tools.test.ts` 补了 `video_status` 的 setup）；独立审查记录见文末。用户决定跳过付费的真实运行，在线测试 `paid` 档的断言已写好但**未运行**。

- **尾帧**（方舟 `return_last_frame`，2026-10-16 查官方文档确认）：
  - 参数默认 false。打开后，查询结果的 `content.last_frame_url` 给出尾帧：JPEG，宽高和视频一致，无水印，有效期 24 小时。文档明说可以用来"以上一个视频的尾帧作为下一个视频的首帧"，没提额外计费。
  - 方舟适配器**每次都请求尾帧**，只在任务成功时读取。如果某个模型或中转站不认识这个参数、在提交时以 400/422 拒绝（报错里提到 `return_last_frame`；408/409 之类不算，中转站可能已经把请求转发出去了），适配器会去掉这个参数**再提交一次**：被拒的请求没有建任务、不计费，重发是安全的；这样尾帧只是锦上添花，不会让整个模型用不了。
  - 下载视频后顺带下载尾帧，有自己的 30 秒超时，失败（非图片、空、过大、超时）不影响视频，也不会拖住付费视频的入账。交付时放在同一 take 旁边：`renders/<shot>/vNNN.last.jpg`，独占创建。说明文件里记 `lastFrame`。台账读入时，读不懂的 `lastFrame` 会被丢掉。
  - 在线测试 `paid` 档在原有那条方舟任务上加了尾帧断言，不多花钱。
- **`from` 续拍**（`src/compose.ts`）：
  - 接受任务 id（`v-…`）或视频路径（工作区相对路径或绝对路径）。
  - 来源必须是已成功、由方舟生成、记录了尾帧的 take。以下情况都在提交前明确拒绝，并给出替代做法（改传 `first_frame`）：MiniMax 或中转站生成的、M3.3 之前生成的、尾帧没下载下来的、还没完成的。
  - 尾帧成为首帧，模式默认 `i2v`；同时给了 `last_frame` 就是 `flf2v`。同时传 `first_frame`，或者模式是 `t2v`/`s2v`，都拒绝。
  - 没指定 `shot` 时沿用来源的镜头。台账 `params.from` 和说明文件的 `from` 记下来源任务。
- **角色**（`characters: ['alice']`）：
  - 从清单查角色（只认清单里自己的键，`constructor` 之类的名字只算不存在），名字不存在就列出已登记的角色。
  - 描述加进提示词。参考图（`refs`，只允许在文件名里用 `*`/`?`，经 `ctx.fs.listDir` 展开）在 `s2v` 下发送，和手动传的 `reference_images` 合并去重。
  - 通配不分大小写，跳过以 `.` 开头的隐藏文件（`.DS_Store`，以及 exFAT/SMB 拷贝留下的 `._front.png`）。匹配不到文件算错误；列目录失败（权限等）照实报告，不说成"匹配不到"。`s2v` 下，角色参考图与手动传的参考图合并去重后超过 9 张就在提交前拒绝（保守上限，方舟最多收 9 张；通配很容易一下子匹配一整个文件夹）；不发参考图的模式不受这个限制。
  - 请求没指定模式、又带了参考图时，自动变成 `s2v`；模型不支持 `s2v` 就拒绝，并提示改用 `mode: t2v` 只发描述。显式指定的其他模式只发描述，结果消息里会说明参考图没发。
- **空提示词**：在拼接风格和角色之前，先检查用户自己的提示词，所以有风格或角色时，空提示词同样在提交前被拒（审查发现：之前会被风格文字"填满"而真的提交付费）。
- **跨工作区续拍**：用任务 id 续拍另一个工作区的 take 时允许，但结果消息里会说明尾帧是从哪个工作区读的。
- **项目风格**：清单里的 `style` 加到每次的提示词后面。实际发送的提示词是：原提示词 + `Characters:` 段 + `Style:` 段。台账 `params.prompt` 保留用户原话，`params.sentPrompt` 存实际发送的版本，另记 `style` 和 `characters`。指纹按实际发送的提示词计算，所以改了清单里的风格就算新请求。
- **指纹不含 `shot`**（M3.2 审查里提到的问题，决定不改）：同样的输入换个镜头，仍然是同一次付费生成；如果把 shot 算进指纹，被内容审核拒过的输入换个文件夹就能再发一次。所以去重窗口内，同样的请求发到另一个镜头会被当作重复拒绝。
- **`video_status` 不带 `task_id`** 时多返回一个 `setup`：
  - 是否启用、默认的供应商和模型。
  - 每个供应商：key 状态（已设置 / 不需要 / 缺失及原因，从不给出 key 本身）、能否用 `from` 续拍、模型及其模式、时长、分辨率、画幅。
  - 当前工作区：无 / 不可用（包括清单文件读不出来）/ 默认布局 / 有清单 / 清单无效（附错误）、权限档位、`renders` 目录、已登记角色、是否设了风格。
  
  文本输出里先给一段摘要。带 `task_id` 时 `setup` 为 null。
- **`video_export` 工具已删除**。面板 API 的 `export` 和 `exportArtifact` 留到 M3.4 随工作台一起删；客户端仍然认得这个工具名，旧对话里的卡片照常显示。`video_generate` 的工具描述写明了 `shot`/`from`/`characters`/风格的规则，素材可以用工作区相对路径。
- **审查记录、暂不处理**：
  - 风格和角色文字可能让提示词超过供应商的长度上限，这种情况由供应商在提交时拒绝（不计费）；插件不预先检查长度。
  - 不带角色时，手动传入的 `reference_images` 数量不做插件侧上限检查，仍交给供应商。
  - `video_status` 的 `continuable` 按供应商（协议）报告；某个方舟模型不支持尾帧时它仍显示可续拍，要等以后按模型细分。
- **独立审查**：第一轮 1 条 HIGH（有风格或角色时，空提示词会被拼接内容“填满”而真的提交付费）、4 条 MEDIUM（通配匹配隐藏文件、角色参考图无上限、尾帧下载没有自己的超时、测试缺口）及若干 LOW 全部修复；另按审查的开放问题加了“不认识 `return_last_frame` 就去掉再提交一次”。第二轮通过，剩下的 4 条 LOW（重试只认 400/422、参考图上限按实际发送数计、列目录的读错误转成模型能读的错误、无尾帧的提示补上“模型不返回”）随后修掉。

### 17.9 M3.4 实施记录（2026-10-16）

测试 306 → 311 例：删掉了工作台页及其测试，新增 `test/client-live-card.test.tsx`（jsdom，13 例），并改写了面板 API 与客户端注册的测试。

- **删除工作台**：
  - 删掉了工作台页 `panel.tsx` 和侧栏图标 `icons.tsx`，客户端不再注册 `main` 与 `sidebar.panellist`。
  - 面板 API 去掉了 `generate`、`export`（现在返回 404），`exportArtifact` 一并删除。浏览器这一侧不再能提交生成，也不再写文件：视频只在对话里生成（§16.4）。
  - `video_export` 的卡片注册还保留着，旧对话里调用过它的记录照常显示。
  - 包的显示名与介绍（`locale/*.json`）、配置卡标题、README 状态段、代码注释里不再出现"视频工坊 / workbench"。只服务工作台的文案键已删除；`panel.mode.*` 是供应商编辑器在用的，保留。
- **`overview` 按任务过滤**：`GET /video-forge/api/overview?taskId=…` 只返回 `{ ok, tasks: [该任务的行 + artifactState], active }`，不查供应商和凭据，所以一页里卡片再多也不贵。未知的任务 id 返回 404，空的 `taskId` 返回 400（而不是“列出全部”）；回答之前先等台账读完，免得刚重启时把每个任务都说成不存在。
  - `artifactState` 取值 `present` / `missing` / `null`，判断标准与媒体路由一致：工作区里的视频要求真实路径仍等于写入时记录的路径；`$DSH_HOME` 里的按跟随链接后的文件判断。
  - 信任门不变（只接受本机或已配对设备）。
- **实时卡片**：
  - 实现方式：没有用调研里提到的 `inject.keyedHooks`，改用 `ui-deliverables` 的做法——通过条目的 `inject` 注入普通函数 `liveTasks: { source(taskId), cancel(taskId) }`，卡片用 React 的 `useSyncExternalStore` 订阅。同一个任务 id 永远返回同一个 source 对象，所以订阅的身份是稳定的。
  - 轮询规则（`src/client/live-tasks.ts`），按引用计数：
    - 第一张卡片订阅时问一次。
    - 生成中（提交中 / 排队 / 运行）每 3 秒问一次；等宿主自己重试的任务（孤儿 / 结果未知）和出错之后，每 30 秒问一次。
    - 任务结束（成功 / 失败 / 已取消）就停止；最后一张卡片卸载时也停止。
    - 面板 API 回答 403（非本机且未配对的浏览器）或 404（这台机器的台账里没有这个任务，比如别的 profile 的对话记录）时永久停止，卡片保持显示冻结时的结果，不刷错误。
    - 取消时如果正好有一次查询在途，那次回答可能是取消之前的状态，所以在它之后再查一次。
    - 回答里只取请求的那个任务；格式不对的回答记为错误，不会卡住。插件卸载后 store 不再发请求。
    - 因此满屏的历史卡片，每张只在加载时问一次——还是能发现视频已被移走。
  - 卡片内容：
    - 实时数据一到就覆盖结果冻结时的数据。
    - 标题随状态变化（成功时为"视频已生成"）。
    - 有进度时显示进度条（`role="progressbar"`）。
    - 播放器。
    - 位置文字（工作区相对路径，或留在工作区外的原因）。
    - 视频被移走、删除或替换时，显示"视频已从保存位置移走或删除"，不放坏掉的播放器。
    - 错误信息；轮询失败时保留上一次的数据并注明。
    - 实时数据确认任务仍在排队或运行时，才显示“取消”按钮（只凭冻结的结果不显示）。点击后显示供应商的回答并立即刷新；取消被接受后按钮保持禁用。卡片在请求途中被卸载也不会出错。
    - 进度条有可读的名称，状态与取消结果用 `aria-live` 播报。
  - 没有注入 store 的地方（测试、别的组合），卡片按冻结的结果显示。
- **隔离实例里用真浏览器检查**（2026-10-16，npm 0.2.0-rc.2，重新打包安装；新依赖 `yaml` 已正确装进 profile）：
  - 侧栏没有工作台入口。
  - `overview?taskId=` 返回该任务的行且不带 providers；`generate` 返回 404。
  - 打开 M3.1 留下的对话，其中 `video_generate` 卡片取到了实时数据，标题"视频已生成"、位置与大小正确，`<video>` 加载完成（`readyState` 4，时长 5.18 秒）。
  - 把视频文件临时移走再刷新，卡片改为显示"视频已从保存位置移走或删除"，没有播放器；之后已把文件移回。
  - 运行中进度和取消这两种状态**没有在真实实例里跑**：那需要让 agent 调一次工具，会产生付费的 LLM 调用，按用户的要求跳过了，由 jsdom 测试覆盖。
  - 检查完已关闭实例，端口释放，没有残留进程。
- **独立审查**：第一轮通过（0 CRITICAL / 0 HIGH），2 条 MEDIUM 已修：403/404 不再每 30 秒重试、每张卡片刷错误；取消时在途查询导致刷新被丢。LOW 也基本修掉：空 `taskId`、先等台账、只取请求的那一行、轮询异常、store 卸载、取消的失败和卸载路径、无障碍、陈旧注释、README 的工具数、6 个无用文案键、`$DSH_HOME` 产物的在位判断、单任务查询只排序一次，并补了对应测试；未用的 devDependency `dsh-client-ui-sidebar` 已移除。
  - **暂不处理**：
    - 角标仍然轮询完整的 overview。
    - 打开很长的对话时，每张卡片同时发一次请求，没做批量合并。HTTP/1.1 下可能短暂占满连接，实际出现问题再做 `taskIds=a,b,c` 批量查询。

### 17.10 M3.5 实施记录（2026-10-16）

测试 311 → 326 例（新增 `test/notify.test.ts`，用假 agent 驱动，供应商为 fixture）；独立审查记录见文末。

- **哪些任务通知**：被开机对账或孤儿重试接管（台账记 `takenOverAt`），并最终结束（成功、失败、已取消）的任务；同时要求任务记录了提交时的会话、还没通知过（`notifiedAt`）、没有放弃通知，也没被标记为 `quiet`。
  - 盯守 job 被杀时（jobs 事件里 `cause: 'kill'`），只要任务还没通知过，就标记为 `quiet`，之后永不通知。被杀的情况包括：模型的 `job_kill`、用户在界面上停止、会话被归档。
    - 这比 `tool-jobs` 宽：`tool-jobs` 只对模型自己的 `job_kill` 保持沉默。这样做是有意的：这几种都是主动不再跟进，归档后更不应该再把会话恢复起来。
    - 即使被杀时任务已经因为下载中断变成了孤儿，也照样标记。
  - 被接受的取消（`video_cancel` 或卡片上的取消按钮）同样标记为 `quiet`：调用方已经拿到了结果。
  - 宿主卸载（`teardown`）不算主动停止：重启之后任务照样通知。
- **怎么送达**：沿用 `dsh-schedule` 的做法。在 `agents.withoutInitiator` 里调用 `sessionController.resolveAgent(会话 id)`，拿到（或恢复）会话的 agent；agent 空闲时用 `followup` 唤醒，正忙时用 `inject` 放进它下一步会读的收件箱；然后 `sessions.flush`。
  - 消息是 user 角色，来源为插件自己的 `{ kind: 'video-forge', form: 'notice', summary: 'video <id> <状态>' }`（摘要不超过 120 字）。正文直接写结果与产物位置（这条路径上没有 `job_output` 可读）；成功时提醒"不要重新提交"，失败时要求先查 `video_status`。
  - 消息形状与 `createUserMessage` 一致（随机 id、深冻结），因此不新增 `dsh-llm` 依赖。
- **防重复**：flush 成功之后才写 `notifiedAt`。语义是"至少一次"：两步之间崩溃会重复一次，但不会漏发；flush 没确认、消息却已进了收件箱时，重试也会多送一次。
  - 进程内同一任务同时只投递一次；每次投递前都重新读一遍这一行，所以重叠的几轮（审查发现过）不会把同一条通知送两次。
  - 投递失败（会话不存在、flush 没确认、抛错，或 60 秒内没有回应）会计入 `noticeAttempts`，并记下原因 `noticeError` 和时间 `noticeLastAttemptAt`。
  - 两次尝试至少间隔 4 分钟，所以开机时几轮挤在一起，也不会在几秒内把机会用完。第 3 次失败后写入 `noticeAbandoned` 并停止。
- **触发时机**：开机对账结束后、每轮孤儿重试结束后、对账接手的进程内盯守结束时（`onExit`），以及会话服务就绪时。开机那一轮不等待投递完成：恢复会话再慢，也不能拖住孤儿重试。
- **隔离实例里的实测发现**：开机对账跑完时，插件的 `ctx.get('sessionController')` 还拿不到（`agents` 与 `sessions` 已经在了）。所以改成用 `ctx.inject(['sessionController', 'agents', 'sessions'])` 等这三个服务就绪，再把它们交给通知模块，并立即投递积压的通知；服务卸载时撤回。服务没就绪时通知只是等待，不计失败次数。
- **隔离实例重启实测**（2026-10-16，免费）：
  - 在实例配置的地址（`127.0.0.1:34800`）上起了一个 fixture 版"方舟"，里面有一个已完成的任务；台账里预置一条运行中的行，会话 id 是一个不存在的会话。
  - 重启后，开机对账接手了这条任务，下载了视频和尾帧，通知送到了真实的会话控制器，得到回答 `session "session-m35-does-not-exist" not found`，记为第 1 次失败。这证明真实组合里整条链路是通的。
  - **没有实测"唤醒真实会话"这最后一步**：那会触发一次付费的 LLM 调用，按用户要求跳过了，由单测里的假 agent 覆盖（`followup` / `inject` / flush / 不重复 / 重试 / 放弃）。
  - 实测结束后已恢复台账备份、删除产物，实例与 fixture 均已关闭，端口释放。
- **独立审查**：第一轮要求修改，以下均已修复并补了测试：
  - 1 条 HIGH：重叠的投递轮次会把同一条通知送两次；已复现，回归测试在去掉修复时会失败。
  - 5 条 MEDIUM：
    - 下载中被杀的任务仍会通知；
    - 尝试次数几秒内就用完；
    - 开机一轮等待投递，会拖住孤儿重试；
    - 被接受的取消仍会唤醒会话；
    - 缺测试。
  - LOW 中的代码问题也已修：
    - 供应商的报错原文改为引用并截断，不当作这条 user 消息自己的话；
    - job 与任务的映射按台账文件共享，插件重新加载后仍能认出旧盯守被杀。
  - **审查记录、暂不处理**：
    - 已归档的会话也会被恢复并写入通知。归档门会拦下这一步，不会产生模型费用，但通知会留在已归档的会话日志里。
    - 子代理会话的通知 `resolveAgent` 拒绝，三次后放弃，不会转给父会话。
    - 忙碌 agent 收到的 `inject` 如果被用户取消清空收件箱，就丢了（`tool-jobs` 也一样）。
    - 消息来源没有对 `MessageSourceMap` 做类型声明合并（为了不增加 `dsh-llm` 依赖；运行时与界面都能处理未知来源）。
    - 三个宿主服务按结构类型断言，接口改名要到运行时才会以失败计数的形式暴露出来。
    - 取消被供应商接受的那一刻，若接手任务的盯守正好有一次查询在途，它可能先写下“已取消”并在结束时发出通知，`cancelTask` 随后才写 `quiet`。窗口只有一次请求那么长，接受。
  - 第二轮审查通过；剩下的 LOW 里，时钟回拨、两处过时注释、引用里的引号转义已修。

### 17.11 M3.6 收尾实施记录（2026-10-16）

测试 326 → 327 例（补了一条 HIGH 回归测试）。

- **回写文档**：§3 包结构树、§4 工具（3 个）、§5 界面（聊天卡片）与 §9 产物按 M3 实现重写；§6、§11、§12、§15 里涉及工作台 / `video_export` / 已解决风险的条目同步更新；顶部横幅、依赖规则（`yaml` 进运行时依赖）、§7.1 措辞、§14 里程碑行一并更新。README 重写，示例清单用插件自己的解析器验证过能解析。
- **whole-M3 独立审查**（对 `089536a..1d075fc`，24 个 src 文件 + 测试）：16 个问题——0 CRITICAL、1 HIGH、2 MEDIUM、13 LOW，全部修复。
  - **HIGH**：开机读台账失败后，下一个 `video_generate` 会复用已有 task id、把写入落到旧的付费行。修复：`generate` 改用 `requireLedger`（`ensureLoaded`，失败则拒绝付费、不提交）；`Ledger.add` 在锁内拒绝重复 id。补回归测试。
  - **MEDIUM 1**：开机读失败只能靠写来重试，generate 之前对账、状态、卡片都看到空台账。修复：重试 tick 先 `requireLedger`，读成功后补跑 `reconcile`；`video_status` 与 `overview` 走 `ensureLoaded`，未读时答 503（而非 404，让卡片继续重试）。
  - **MEDIUM 2**：`deliverArtifact` 在视频已发布后仍可能抛错，变成 7 天里每 5 分钟重下载并多发布一份。修复：发布之后的一切包进 try/catch，`sidecarText` 在 promise 链内构建；`params` 读入时按字段规整（`paramsOf`）。
  - **13 条 LOW 全修**：接受的取消不再经 job 钩子发第二次 DELETE；`from` 的尾帧被移动/删除时给 `from` 专属报错、跨工作区注释按 `lastFrame.path` 实际位置；`video_status` 的 `setup` 对会被拒绝的工作区（远程/只读/未知档位）如实说明；lost-artifacts 恢复不再重复通知；审核拦截消息在 `sentPrompt !== prompt` 时提示可能是清单的 style/角色文字；`shot`/`renders` 读入时用 `isShotName`/`isProjectPath` 再校验；卡片只对 `cancelable` 的任务显示取消；`unconfirmed` 卡片标题不再显示"生成失败"；进程内取消句柄在退出时释放；死代码（`activeCount`、`TOOL_NAMES` 等）删除；过时注释更新；`isTask` 不再丢弃 artifacts 非数组的行；`video_cancel` 对孤儿任务说明为何不盲目取消。
- **未决（open question，记入 §15 第 15 条）**：`tool-jobs` 对 job 的 `run` 返回 `{status:'killed'}` 后如何反应、以及插件 re-apply 时旧实例 jobs 以 `teardown` 还是 `kill` 结算——这决定"接受的取消后 quiet"与"teardown 不是 kill"是否端到端成立。需要 DSH 源码才能定，未阻塞。
- **独立审查结论**：修复后 `pnpm check` 全绿（tsc 干净、tsdown 双 bundle、vitest 全绿）。

## 18. M4 实施记录（2026-10-16）

测试 327 → 346 例（新增 `test/skills.test.ts`、`test/prices.test.ts`、`test/cost.test.ts`、`test/guide-consistency.test.ts`）。

- **5 个 skill 注册**（`src/skills.ts` + `assets/skills/*.md`）：`video-project` / `video-prompting` / `video-storyboard` / `video-iterate` / `video-guide`。契约照官方 bundled skill 插件的形状：`ctx.skills.registerProvider`，`rank: BUNDLED_SKILL_RANK`（600）、`source: 'bundled'`、`resourceBase: { kind: 'directory', path }`，正文用 `import.meta.url` 相对定位、`readFile` 按需加载。**可选依赖**：经 `ctx.inject(['skills'], cb)` 条件挂载——组合里没挂 `dsh-skill` 时插件照常工作，工具从不依赖 skill 被加载过。三个 skill（project / storyboard / guide）`userInvocable: true`（首行 `/<name>` 触发），两个（prompting / iterate）只给模型。package.json：`files` 加 `assets`，`@deepseek-ai/dsh-skill` 进 peer + dev。
- **价格表**（`src/prices.ts` + `src/price-source.ts`，**2026-10-21 起按 §21 改造**）：`PriceTable { currency, pricedAt, source, rows[] }`，行按 (providerId, modelId, unit, resolution) 匹配，最精确者胜；分辨率命中比模型命中更细，空分辨率按基础档（token → 720p，second → 768p）。单价不再写死在源码里，而是归一化公网价目文件（`normalizeLitellm`）+ 用户行 + 缓存 + 内置快照四层合成，见 §21。金额 = 用量 × 单价（`estimateCost`），用量来自台账里供应商报告的 tokens / outputSeconds。
- **花费汇总**（`summarizeCost` + `video_status` 的 `cost: true`）：按 (provider, model, shot) 分组，返回任务数、tokens/outputSeconds 合计、估算金额、价格表日期、用量未知任务列表（`unknown` 不计入、单独列出）。总额是已结算且可定价部分之和。
- **事前估算**（`estimateGeneration` + `video_status` 的 `estimate` 参数，只读不提交）：方舟按反推的 token 公式 `宽×高×帧数÷1024`（帧数 = 秒×24+1；480p/720p/1080p/4k × 16:9/9:16/1:1），MiniMax 按秒 × 单价；其他协议或几何返回"无法估算"，从不编数字。
- **一致性测试**（`test/guide-consistency.test.ts`，§16.6）：5 个 skill 正文里提到的每个 `video_*` 名必须真实存在于 `tools.ts` 注册的工具；`video_export`、`视频工坊`、`workbench`、`工作台` 不得出现。
- **模型自检**：不单独做工具，作为 `video-iterate` 的"交付前读 `vNNN.last.jpg` 对照提示词"指导（§16.5 末）。
- **未做/待办**：真实浏览器验证（skill 在隔离实例里被 `/video-project` 触发、`video_status cost` 的文本）没有跑——那是界面/付费环节，留到 M5 前的隔离实例实测；价格表数字是第三方参考，需用户自行核对替换。


## 19. M5 实施记录：视频面板与 mp4 预览（2026-10-19）

**动因**：视频卡片会被 DSH 折叠进"过程"，用户想看片子得先展开过程、再定位到那张卡。这一节记录的是**看片的地方**，不是工作台的回归——面板只读：不提交生成、不写也不删文件（§16.4 第 1 条仍然成立）。

### 19.1 两个功能与落点

- **面板**：右侧栏 **page tab**，两段式注册——`ctx.sidebarRightTabs.register({ id, kind, title, keepMounted, guide })` 声明类型，`sidebar.right.pane.tab` 用**同一个 id**（不是 kind）注册 body。kind 取新值 `video-forge-videos`：复用 shipped kind（files / terminal / text）会接管那个座位。浏览器**没有"新建 tab"菜单**（侧栏「+」写死打开引导页），所以唯一零代码入口是在 `guide[]` 里放一个胶囊；其余入口靠 `ctx.sidebarRight.openTab(kind)`（卡片上的「在侧栏看全部」就是这么来的）。
- **mp4 预览**：不新增 tab 类型，走文件查看器的扩展名注册表——`ctx.documentPreviews.register({ extensions:['mp4'], binaryExtensions:['mp4'], priority:'extension', loading:'renderer' })`，body 按定义 id 注册进 `sidebar.right.tab.document`。mp4 今天在 `unviewable.ts` 的黑名单里，但黑名单只在"没有任何渲染器匹配"时才查，所以注册即生效。**`binaryExtensions` 必须声明**：否则宿主的"纯文本"body 会作为第二视图追加，并在第一个 NUL 字节上失败。
- **取流**：新增 §9 那条同源 Range 路由。不用 `/api/file`（20 MiB 封顶、无 Range），也不用整文件 blob（32 MiB、占内存）——模型支持 4–30 秒、最高 4k，1080p 长片几十 MB，那两条路会**恰好在这个插件自己的产物上失败**。
- **入口**：引导页胶囊、卡片「在文件查看器打开」（用宿主给的 `openFile`，路径取产物的绝对路径）、卡片「在侧栏看全部」。**没有**会话头按钮（用户 2026-10-19 决定）。

### 19.2 面板长什么样（用户定的）

V3 手风琴：按 `renders/<shot>` 分组，**最新一条成片默认展开但不自动播**（自动播要么被浏览器拦、要么得静音，两个都别扭）；互斥——同时只展开一条，点已展开的收起。台账外的文件标「仅文件」。进行中与失败沉到底部两组。**不做**筛选 chip、不把提示词放进列表行、面板里没有取消按钮（取消留在卡片，面板只管看）。行的信息：文件名、状态点与状态词、分辨率/时长/大小；展开后多出播放器、提示词两行、「在文件查看器打开」。

数据是两个来源合并：`/video-forge/api/overview?limit=`（台账）与客户端 `remote.workspaceFiles.list` 扫 `renders/` 两次深度（工作区作用域、SSH 也对、无需新端点，一次列 4 个目录而不是串行）。目录列表**没有 mtime**，所以台账外的行按 `vNNN` 倒序（版本号单调 = 该镜头的生成顺序）；去重靠 `TaskRow.workspacePath`（工作区相对路径），不是绝对路径前缀比较。台账行播放用既有的 token URL；台账外的行走流路由——这也是流路由要同时吃"绝对路径"和"会话 + 相对路径"两种形态的原因。

分组用行的**真实目录**（`renders/hero`），不是从路径反推"镜头"：文件被放到 `media/` 时，标题必须照实说。播放地址与查看器地址用**那一行自己的会话**（`PanelRow.sessionId`），"全部"范围下屏上会话可能不是它的工作区根。行内播放器有失败态（文件被删、token 过期），断掉的片子不会再是一个沉默的黑框。

轮询只在"有任务在进行"且"tab 可见"时发生，并且**一次读取没结束就跳过这一拍**（否则慢宿主上每一拍都会中止上一拍，列表永远停在旧数据）；手动刷新仍然抢占式替换——那是用户明确要的新请求。默认展开只在第一次有数据时落定一次，之后跟着用户的选择，**轮询不会把正在看的那一条收起来**。`keepMounted` 让切换 tab 时保留选中与正在播的片子。读取失败时保留上一次的行并在上方标出错误：一个"看起来正常"的旧列表是最糟的失败方式。

### 19.3 宿主侧的增量

- `TaskRow` 增加 `sessionId`、`workspacePath`、`shot`、`durationSeconds`、`width`、`height`、`resolution`、`aspectRatio`。纯增量：卡片自己的解析器忽略多余字段。实际几何优先于请求参数（请求 1080p 可能回来 1344×768）。
- `overview` 接受 `?limit=`（1..200 = `MAX_TASK_ROWS`，非法值 400）并回报 `features: { stream }`；`video_status` 用自己的 `TOOL_TASK_ROWS = 50` 在调用点夹住，**模型看到的最大行数不变**。
- 新 `src/stream-route.ts`（§9）：注册走 `ctx.connection.fetch`，服务用 `ctx.inject(['connection'])` 读——cordis 把服务的 `ctx` 绑到**读它的**上下文，所以路由随这个 inject 作用域一起撤销（`test/stream-route-wiring.test.ts` 用真实 `HostConnectionService` 钉住了这一点）。
- 客户端新增三个 type-only 依赖（`.../ui-sidebar-right/client`、`.../ui-sidebar-documentpreview/client`、`.../ui-session`、`.../ui-workspace`、`.../client-resources` 的声明）+ `dsh.client.inject` 加一行 `@deepseek-ai/dsh-client-ui-sidebar-right`（模块到达顺序）。devDependencies 整体升到 0.2.1-rc.2（§13）。

### 19.4 实测（隔离实例 0.2.1-rc.2，2026-10-19）

方法照 §13：`DSH_HOME=/tmp/dsh-video-studio-verify/home`、端口 34781、npm 实包 `@deepseek-ai/dsh@0.2.1-rc.2`、插件用 `pnpm pack` 的 tarball 装进隔离 profile。台账用两条 `succeeded` 行（指向真实产物 `renders/hero/v00{1,2}.mp4`）加一条台账外的 `v004.mp4` 播种，**一次付费生成都没跑**。

| 检查 | 结果 |
|---|---|
| 引导页胶囊 | ✅ 右侧栏「+」→「视频 / 播放本项目生成的片子」，点开就是面板 |
| 面板 | ✅ 本工作区 3 / 本会话 2 / 全部 3；`renders/hero` 一组 3 行；`v004` 标「File only」；最新成片默认展开，播放器 `readyState 4`、5.167s、1344×768，源是台账 token URL |
| 台账外的行 | ✅ 走流路由（相对路径 + `sessionId`），面板内播放正常 |
| 文件查看器 | ✅ 「在文件查看器打开」开出 `v002.mp4` tab，同一个 mp4 渲染器用绝对路径走流路由播放；工具栏带「Read the file again」与「Open in QuickTime Player.app」 |
| 流路由 | ✅ 带浏览器 cookie：`Range: bytes=0-99` → 206 + `content-range: bytes 0-99/1585936`；开放 range → 206 全量；HEAD → 200；越界 → 416；无 cookie → 401 |
| 卡片入口 | ⚠️ **没在浏览器里点过**：卡片只出现在真实 `video_generate` 工具卡里，而隔离实例没有模型 key。由 jsdom 测试覆盖（交给查看器的路径取自产物、面板按钮回调、无 owner props 时不出现） |

**独立审查后又修的一批**（提交 `699bcdb`、`3fade67`）：读取失败后静默保留旧行（错误行被"首次无数据"这个条件挡住）、轮询中止自己的读取、默认展开被每次轮询重算（会把正在看的那行收起）、跨会话行的路径按屏上会话解析（"全部"范围下会打开另一个工作区里的同名文件）、分组标题套用 `renders/` 前缀（`media/` 下的片子被显示成 `renders/media`）、行内播放器没有失败态、扫描的 `truncated` 被丢弃、mp4 渲染器从不回报 `failed()`（宿主的失败行与"重试"永远不出现）、同一 tab 换文件时 `broken`/`source` 残留。测试从 420 加到 438，新增 `test/client-panel-data.test.ts`。

**实测发现并修掉的两个缺陷**（提交 `ae85152`）：
1. `ctx.get('remote')` 之后读 `.workspaceFiles` 被 cordis 直接拒绝（`cannot get property "remote.workspaceFiles" without inject`）——面板首帧就崩，DOM 里只剩一个空的 `data-slot-error`。改成在自己的 `ctx.inject(['remote.workspaceFiles'])` 里取服务、存进闭包；服务缺失时面板仍列台账，扫描那一行说明原因。
2. 成片行把 `progress: 1` 画成 100% 进度条，视觉上像行底一条蓝色选中带。改成只有进行中的行才画进度条。

### 19.5 没做 / 留到以后


- **缩略图**：每行一张首帧＝每行一次媒体请求（窗口 1 MiB），列表长了不值得；现在用矢量占位方块，展开才有播放器。以后要真封面，先看 `vNNN.last.jpg`（有尾帧时），或给流路由开一个只回首帧的小窗口端点。
- **面板不动工作区**：不删、不重命名、不导出。
- **只认 mp4**：`mov/webm/m4v` 继续显示"无法预览"，放开要同时改渲染器的后缀声明与 `STREAM_MEDIA_TYPES`。
- **卡片入口的浏览器实测**：需要一次真实（付费）生成，留到有 key 的隔离实例里补。

### 19.6 修订：面板只列本工作区的片子（2026-10-20）

用户 2026-10-20 的要求原话：**"侧栏中不要出现'不在工作区'的视频了。"** 这推翻了 §19.2 当时"落在外面的片子也照样列进来、只是分组标题写'不在工作区'"的做法。

- **规则**：面板列出的每一行，其成片必须能定位到**本工作区内的相对路径**（`TaskRow.workspacePath`，或 `renders/` 扫描结果）。定位不到的成片**一律不列**——包括落在 `$DSH_HOME` 的（只读会话/非工作区提交）和其它项目工作区里的（那是那个项目自己的面板的事）。**"全部"范围是"这台宿主台账里所有落在工作区里的片子"，不是"台账里的每一行"**：范围 chip 改的是归属，不是这条底线。
- **不列但要说**：`PanelView.hidden = { count, unmapped }`，面板在列表上方给一行说明。`unmapped`（宿主端整份 `workspacePath` 字段都没有 = 客户端与宿主端来自不同构建，典型是改完没重启宿主）单独一句话，指明"重启 DSH 后才会出现"，否则用户只会看到面板空了。
- **没有成片的任务照旧列**（进行中、失败）：那是本项目的活，也是面板存在的理由。判据是"有没有产物"（`artifactLocation !== null`）而不是"有没有路径"。
- **删掉「不在工作区」这个分组标题**（`panel.group.elsewhere` 一并删除）：既然不列了，就没有这个分组。剩下的分组标题只可能是真实目录；理论上目录为空的根级文件用 `panel.group.root`（工作区根目录）兜底。
- **成因不只是设计**：这次现场的那条片子其实**在**工作区里（`aivideo/renders/test-railway/v001.mp4`），只是运行中的宿主端是 14:50 启动的、`lib/` 是 18:14 重建的，投影里没有 `workspacePath`，于是被当成"不在工作区"塞进同一组。所以这条修订同时修掉了一个**说谎**的缺陷：宿主端不上报路径 ≠ 视频在工作区外。旧行为把它俩混为一谈（`directory === ''`）。
- 代价与取舍：宿主端未重启期间，本工作区的成片会**不显示**（只留一句"读不到所在路径"）。选择不显示而不是猜，是因为猜错的代价是另一条更糟的承诺——告诉用户在文件查看器里打不开的位置。

**实测**（隔离实例、真浏览器，2026-10-20）：`pnpm check` 443 例全绿（+5）。隔离实例仍用 §13 那套（`DSH_HOME=/tmp/dsh-video-studio-verify/home`、端口 34781、npm 实包 `@deepseek-ai/dsh@0.2.1-rc.2`、tarball 装进隔离 profile 且 `sha256` 与仓库 `lib/client.js` 一致）。台账沿用 M5 播下的两条工作区行，**再加一条播种行**：产物落在 `$DSH_HOME/dsh-video-forge/outputs/`、`location` 字段整份不写（= M3.2 之前的老行，也是"落在工作区外"的最常见形状），提交会话却是本工作区的——所以这条能不能列出来，只取决于"片子在哪"，与归属无关。

| 检查 | 结果 |
|---|---|
| 宿主投影 | `overview` 返回 `features:{stream:true}`；两条在工作区的行带 `workspacePath: renders/hero/v00{1,2}.mp4`，播种行 `workspacePath: null` |
| 面板（本工作区） | 只有 `renders/hero` 一组三行（v001、v002 台账行 + 台账外的 v004 标 File only），**没有「不在工作区」组**；计数 `本工作区 3 / 本会话 2 / 全部 3` |
| 被挡住的片子 | 列表上方一行 `1 video(s) this plugin made are in no workspace, so they are not listed.`——播种行被挡下并说明了原因 |
| 切到「全部」 | 仍是同一组三行、同样计数，播种行依旧不出现（范围改的是归属，不是这条底线） |

**没被真浏览器覆盖的**：`unmapped` 那句话（宿主端不上报路径）需要让客户端与宿主端来自不同构建，隔离实例里两边一致，所以只有 jsdom 覆盖（`test/client-video-panel.test.tsx` 两条 + 模型测试两条）。另外中文文案没在浏览器里看（实例语言是英文），只由字典的 `Record<VideoForgeKey,string>` 类型保证中英键集一致。

## 20. M6 实施记录：对话栏的视频模型 chip（2026-10-20）

**动机**：在这之前，"这次用哪个模型"只能在对话里说（`video_generate` 的 `provider`/`model` 参数），一次性的，而且**没有一眼可见的"当前用谁"**。配置卡管的是全局默认（填 key 必须它），清单管的是项目默认；缺的是"这个对话现在用什么"。

用户 2026-10-20 拍板的三条即 P14：

| 项 | 决定 |
|---|---|
| 作用域 | **会话级 chip**：新会话回到清单/设置的默认，不跨会话串味 |
| 优先级 | **显式参数 > chip > 清单 `defaults` > 插件设置默认** |
| 范围 | **本版包含参数菜单**（模型 + 时长/分辨率/画幅），一个 chip 点开分两段 |

### 20.1 座位

`conversation.input.right`：`kind:list`、`scope:session`、宿主 **无内置占用**（`slot-catalog.ts` 的 `occupants: []`），标准 props 自带 `sessionId`，声明方是 `conversation.composer.bar` 的 occupant（`client-ui-conversation`）。同类先例是 `dsh-web-search-enhanced` 的搜索连接下拉；DSH 自己的 LLM 模型选择在 `conversation.input.model`，两者不抢。`id` 用 `video-forge.model`（新 id 是"加在我旁边"，复用宿主 id 才是"顶掉它"），`order` 15，`locale` 是本插件命名空间。

旧宿主没有这个座位时 `ctx.slots.inject` 的 callback 根本不会跑，chip 直接不存在，工具照旧按 参数 → 清单 → 设置 解析——不需要特性探测。

### 20.2 解析链与"来源"追踪

`generate()` 里两层依次填充，`withSessionSelection`（chip）在 `withProjectDefaults`（清单）之前，因此高优先级层填过的字段不会被低层覆盖；两层都返回 `{ input, target, fields }`，`mergeFilled` 只合并"谁填的"，输入已经是链式结果。工具结果多一句 `the video chip in this conversation set ark/seedance-2.0, 5s, 720p — pass … explicitly to override it for one take`，`video_status` 的 `setup.selection` 也报当前选择。

**为什么这么啰嗦**：会话级时长默认值是"5 秒默认悄悄把 10 秒镜头截短"的那类陷阱。所以三层都点名：结果里说 chip 给了什么，拒绝时说清是 chip 还是清单（`defaultSourceText`：`the video chip in this conversation` / `the defaults in video-project.yaml`）。模型是这两句话的读者。

**最后一层对几何参数是空的（2026-11-19 核对）**：`Config`（`src/config.ts:24-40`）只有 `defaultProvider`/`defaultModel`，没有时长/分辨率/画幅的默认项。所以"插件设置默认"这一档只对供应商和模型成立；三个几何参数实际是三层（参数 > chip > 清单 `defaults`），三层都没给就不进请求体，交由供应商默认（§7.1 表格里那列"默认"）。`assertGeometry`（`src/settings.ts:182`）只在某层真的给了值时才校验，模型声明为空列表表示"供应商决定"。为此把几处把它写成"再落到插件设置"的文案改成实情：`src/tools.ts` 的工具描述与 `setupText`、`src/operations.ts` 的 `selectionProblem`、`src/client/locales.ts` 的 `chip.autoHint`、README 中英两版、`assets/skills/video-guide.md` 与 `video-prompting.md`。

**抓包级回归（2026-11-19 补）**：`test/workspace-project.test.ts` 新增六条用例，直接读 fixture 收到的创建请求体，确认三层给的值逐字进入 body：chip 选的 `10`/`4k`/`adaptive`（`4k` 与 `adaptive` 必须原样透传，不能被"安全默认"改写）、清单 `defaults` 的 `5`/`1080p`/`9:16`、参数覆盖 chip 时其余字段仍来自 chip；未设过的字段在 body 里**不存在**（不是 `null`）；超出声明范围的时长与 `-1` 都在 POST 之前被拒且 `posts === 0`。

### 20.3 失效、冲突与"不许说谎"

用户选的规则是"按当前模型过滤 + 切换时清掉不兼容项并提示"：

- **模型列表**按配置渲染，缺 key 的标 `no key` 但仍可选（用户可能正要去填 key）。
- **参数值**只列当前模型声明的；chip 里还没选模型时列所有已配置模型的**并集**，并提示"实际使用的模型必须声明你选的那个"。
- **换模型**：`pruneSelection` 清掉新模型没声明的参数，并提示"已清除 分辨率, 画幅"。**模型"什么都没声明"也算没声明**——保留会让参数生效而菜单显示未选，这是 chip 绝不能有的状态。
- **chip 里的模型从设置里删掉**：chip 标红并写明"所选模型已不在设置里"，**不自动换一个**、也不自动清空（清空是用户的动作）。生成会被拒绝并点名是 chip 的原因——和"不静默回落到默认模型"一致（提交到错误端点要花钱）。
- **chip 的值与最终模型不兼容**（例如没选模型、清单的模型声明里没有它）：提交前拒绝，列出允许值，不花钱。

### 20.4 为什么参数里没有 `mode`，也没有自由输入

- `mode`（t2v/i2v/flf2v/s2v）由**素材**决定：把它做成会话默认，等于埋一个"没传 `first_frame` 却按 s2v 提交"的坑。它继续由参数与素材决定。
- 参数值只用模型声明的列表，**不做自由文本**：模型什么都没声明时，chip 说"该模型没有声明这一项，由供应商决定"（对话里传参仍然可以）。内置预设认识的模型 id 不算这一列：配置里没写也会按预设声明显示，见 §20.9。给一个不能校验的输入框，代价是提交时才发现不合法。
- **时长用滑动条**：滑块以声明值列表的**索引**步进（`min=0`、`max=值个数-1`），拖动取 `values[index]`，所以 `[5, 10]` 这种不连续的列表照样能用；只声明一个值的模型仍是单值按钮，不做一个只有一格的滑条。分辨率与画幅保持按钮。没选时长时读数与 `aria-valuetext` 都写"不设"：滑块停在起点只是操作位置，不能被读成一个具体秒数；清空仍靠旁边的"不设"按钮，因为滑条本身回不到 null。

### 20.5 写边界（§16.4 不变）

浏览器这一半新增的唯一写是 `PUT/POST/DELETE /video-forge/api/selection`，落 `$DSH_HOME/dsh-video-forge/selections.json`（`src/selection.ts`，原子写、0600、按 `updatedAt` 保留最近 200 个会话）。它**不写工作区文件、不提交生成、不写凭据**，所以不构成工作台的回归。

失败语义按"偏好文件"定位：文件缺失或解析不了就是空表（下次写覆盖它）；**单行**读不了不连累别的会话；只有"读失败的真正原因是 I/O"（例如路径是个目录）才**拒绝写入**并在 chip 里显示原因——覆盖一个读不到的文件会把别的会话的选择一起抹掉。`get()` 读失败返回 null 而不是抛：一个坏掉的偏好文件不能挡住生成，这时工具结果会附一句"选择文件读不到，本次按参数→清单→设置走"。

### 20.6 实现落点

| 文件 | 内容 |
|---|---|
| `src/selection.ts` | 会话选择的类型、校验（provider/model 成对、时长上界）、`SelectionStore`（共享实例、原子写、上限淘汰、读失败拒写） |
| `src/provider-presets.ts` | 内置模型目录；`capabilityFallback` 提供共享的"空声明 → 预设"解析（§20.9） |
| `src/operations.ts` | `withSessionSelection` / `withProjectDefaults` / `mergeFilled` / `defaultSourceText` / `fieldsClause` / `chipContribution`；`describeSetup` 的 `selection`；`estimateGeneration` 接受 chip（估算与实际请求走同一条链）；`describeProviders` 的空声明回退与 `capabilitiesFrom`（§20.9） |
| `src/panel-api.ts` | `selection` 的 GET/POST/DELETE、`?session=` 校验、`SelectionError → 400` |
| `src/tools.ts` | `SETUP_SCHEMA.selection`、`setupText` 一行、两个工具描述 |
| `src/client/panel-api.ts` | chip 的类型与三个调用 |
| `src/client/model-chip.ts` | 纯判断：目标解析、可用值（模型/并集）、淘汰、标签与警告、摘要；`resolveModelCapabilities` 对旧宿主的空声明套内置预设（§20.9） |
| `src/client/model-chip.tsx` | 控件：`popover` 顶层菜单（不支持时降级成内联，靠 React 的 display 控制）、两段菜单、保存后回写本地状态、错误与提示就地显示 |
| `src/client/index.ts` | 注册 `conversation.input.right` |
| `assets/skills/*.md` | `video-guide` / `video-project` / `video-prompting` 写明优先级与 chip 的边界 |

**客户端实现注意**：`popover` 属性不在 React 18 的 DOM 类型里（spread 进去）；**不支持 popover 的组合里不能留这个属性**——jsdom 会按 `[popover]:not(:popover-open)` 把它算成 `display:none`，于是菜单"打开了但看不见"。所以属性只在 `'showPopover' in HTMLElement.prototype` 时加，可见性始终由 React 的 `open` 状态决定，浏览器则通过 `toggle` 事件把它同步回来（Esc、点外面关掉）。bundle 仍然只 `require` react 与 react/jsx-runtime。

### 20.7 被否决的方案

| 方案 | 否决理由 |
|---|---|
| 两个 chip（模型 / 参数分开） | 输入框右下角已有搜索连接下拉，再挤一个控件窄窗口会换行；参数与模型本就强相关 |
| 参数写进 `video-project.yaml` | 要浏览器写工作区文件，破只读边界；而且项目级 ≠ 会话级 |
| 冲突时一律报错、不清理参数 | 每次换模型都要用户自己回去改一行 |
| 不兼容参数静默丢弃 | 时长/画幅会悄悄变成供应商默认，正是本项目最反对的那种谎 |
| chip 里放 `mode` | 见 §20.4 |

### 20.8 没做 / 留到以后

- chip 里不做自由文本参数值，也不做"在 chip 里填 key"（key 仍在配置卡）。
- 不做"跨会话记住上次选择"：会话级是用户定的作用域；要固定整组镜头用清单。
- 参数菜单不带 `generateAudio`、`sizes` 这类供应商特有的字段。

**实测**（隔离实例 + 真浏览器，2026-10-21）：`pnpm check` **489 例全绿**（M5 收尾 443 → +46：selection 存储 12、链路 5、`tools` 的 setup 1、面板 API 5、chip 纯函数 13、chip 渲染 8、客户端接线 1、其余为既有用例调整）。隔离实例仍按 §13：`DSH_HOME=/tmp/dsh-video-studio-verify/home`、端口 34781、npm 实包 `@deepseek-ai/dsh@0.2.1-rc.2`、tarball 装进隔离 profile（`sha256` 与仓库 `lib/client.js` 一致）。插件配置用一份 seed patch 提供两家供应商、三个模型（`ark` 两个 → 缺 key，`fixture` → 回环免 key），这样 chip 的"缺 key"分支也被真实渲染到。

| 检查 | 结果 |
|---|---|
| 座位与外观 | 输入框工具行里出现 `🎬 Video model ⌄`，就在宿主的 `Select model`（LLM 模型选择）**左边**，没有顶掉任何宿主控件 |
| 打开菜单 | 点开后是顶层 popover（不受 composer 裁剪），两段：`Model`（Auto + 三个模型，右上角标 `ark · no key` / `fixture`）、`Parameters`（Length / Resolution / Aspect ratio，各带"不设"） |
| 写入 | 点 `Seedance 2.0` → `$DSH_HOME/dsh-video-forge/selections.json` 出现该会话的行（`0600`、`version:1`）；随后点 `10s`/`1080p`/`9:16`，三处都被存下，触发器变成 `Seedance 2.0 10s · 1080p · …` 并带红色 `!`（该供应商缺 key） |
| 换模型的清理 | 切到 `Seedance 2.0 Fast`（只声明 5s/720p/16:9）→ 存储里三项**全被清空**，菜单里给出 `Cleared Length, Resolution, Aspect ratio: the new model does not declare them.`，参数行只剩该模型声明的值 |
| 恢复自动 | 点 Auto → 该会话的行**从文件里删除**（不是写成空值），`GET /video-forge/api/selection?session=…` 返回 `selection: null` |
| 缺 key 的分界 | 选 `Fixture (no key needed)`（回环）→ 触发器**没有**红色 `!`；选 `ark` 的模型就有。说明警告跟随凭据状态，不是写死的 |
| 持久与作用域 | 刷新页面后 chip 仍是 `Fixture (no key needed)`（同一个会话 id 的选择留住了）；另一个会话 id 的 `GET` 仍返回 `null`（作用域是会话，不是全局） |
| 关闭行为 | `Escape` 关掉菜单：`:popover-open` 为 false、`display:none`、`aria-expanded=false`（React 状态与浏览器状态同步） |
| 面板 API | `GET`（带矩阵与凭据状态）、`POST`（校验后落盘）、`DELETE`、缺 `?session=` → 400、非法 body（`model` 单独给、时长 -1、200 字以上的 id）→ 400 且不写盘、`PATCH` → 405 |
| 收尾 | `close --all` + `kill`；`lsof -iTCP:34781` 为空、无孤儿宿主进程；用户的 3080 实例（`GET /` → 401，登录墙原样）**全程未被写入** |

**真浏览器抓到的一个缺陷（已修）**：菜单**一加载就是打开的**。`popover` 的"关闭即 `display:none`"来自 UA 样式表，而本控件的 `.dvf-chip-panel { display:flex }` 以类选择器把它盖掉了，于是面板在没点开时也常驻显示、把触发器压在下面。修法是补一条 `.dvf-chip-panel[popover]:not(:popover-open) { display:none }`（只作用于真的带 `popover` 属性的元素，降级路径仍由 React 的 `open` 控制）。这一条 jsdom 覆盖不到——jsdom 没有 popover API，走的是降级分支。

**真浏览器没能覆盖的**：宿主侧"chip → 生成"的整条链（隔离实例没有 LLM key，无法让模型真的调一次 `video_generate`）。这条链由 fixture 供应商的真实 socket 集成测试覆盖：`test/workspace-project.test.ts` 里五条新用例断言了 chip 压过清单、参数压过 chip、chip 值不被模型声明时**不花钱就拒绝并点名 chip**、chip 的模型消失时拒绝而不是回落、以及 chip 不跨会话串味。

### 20.9 能力声明的来源与回退（2026-11-19）

**现场**：`~/.dsh/profiles/web/cordis.patch.yml` 里 ark 的两行模型（`doubao-seedance-2-5-260628`、`doubao-seedance-2-0-260128`）有自定义 `label`，三个能力数组都是空的。schema 把数组默认成 `[]`，读作"供应商决定"（§7.1），于是 chip 三项全显示"该模型没有声明这一项"，一个按钮也没有；而 `src/provider-presets.ts` 对这两个 id 是有完整声明的。配置卡只把预设填进"`label` 为空且三数组全空"的行，这两行因此永远补不上。

**决定**（用户 2026-11-19）：不改用户配置，改成读取时回退。`ProviderStatus` / `ChipModel` 增加 `capabilitiesFrom: 'config' | 'preset'`：

- 只在精确命中 `(protocol, id)` 的内置预设、且预设至少声明三者之一时回退。未知 id 保持空，不编造；`sora-2` 这种预设本身三数组皆空的也不假装声明。
- 只回退**三个数组全空**的行。用户填了其中一两个的"部分声明"原样保留，这是有意的保守选择：那已经是人工判断，不能拿预设盖掉。
- `label` / `modes` / `cancelable` / `generateAudio` 的既有语义不变。
- host（`describeProviders`）回退并标记来源；client（`resolveModelCapabilities`）对旧宿主返回的空数组套同一份预设，所以宿主端还没升级时客户端也能补。不过 client bundle 由宿主在启动时读进内存（`packages/client/modules/src/index.ts:1112`），要拿到新代码仍需重启宿主，单刷新页面不算。能力来自预设时，chip 在参数区说明这几项是按内置模型声明补的，配置里并没写。
- 参数没选时请求仍然不写这三个键（§7.1、§20.2），供应商默认行为不变。

**配置卡**：`changeId` 判断"什么都没声明"时不再要求 `label` 为空，`label` 仅在为空时才补；旧行或手输 id 的行改了 id 也能带上能力。已经声明过任何一项的行照旧不覆盖。

**为什么不写回配置**：`~/.dsh` 下是用户的真实配置。插件没有理由替用户把空数组改成具体值：那会把"供应商决定"悄悄变成一组硬编码选项，以后预设更新时旧值还会继续生效。

## 21. 价格表远端化：直接消费 LiteLLM（2026-10-21 设计并实施）

§16.5 的三层数字里，第 2 层"估算金额"一直靠 `DEFAULT_PRICE_TABLE` 两行手写单价（28 元/百万 token、0.3 元/秒）。2026-10-21 核对官方刊例价，这两行**当时就已经是错的**：Seedance 2.5 720p 实为 70 元/百万 token（低 2.5 倍），MiniMax H3 768P 国内刊例 0.50 元/秒（低 40%）。价格不是"可能过期"，是"必然过期且过期方向不可预测"，所以改成消费上游。

### 21.1 决定（用户决策 2026-10-21）

| 项 | 决定 | 理由 |
|---|---|---|
| 数据源 | **直接消费 LiteLLM 的 `model_prices_and_context_window.json`**；不自建价格库、不抓官方页面 | 实测唯一"现成 + 每天自动更新 + 机器可读 + 覆盖两家协议"的视频价格源；官方没有价格 API（账单接口要 AK/SK） |
| 分发 | **raw GitHub 的 `main` 分支 URL** | 用户决策；实测可取、带 `ETag` |
| 新鲜度 | **跟 `main` + 严格校验 + last-good 缓存**，不钉 commit | 钉 commit 等于回到"改版本才更新"，与初衷相悖；上游 schema 漂移由校验和旧快照兜住 |
| 维度 | **价格行加可选 `resolution`** | 上游基础键 = 720p/768p；只读基础键会让 1080p 低估 10%、MiniMax 2K 低估 **39%** |
| 离线 | **内置快照**（按同一归一化规则生成的当前正确值）+ 标注 stale；**未知不当 0** | "旧"可接受，"错"不可接受；现在的内置值恰是最坏情况 |
| 汇率 | **常数 7.0**，不联网取汇率 | 上游自述"人民币刊例价 ÷ 7.0 折成美元"，反推可精确还原刊例价；多接一个汇率 API 只是多一个失败点 |
| 币种 | 继续 **CNY**；MiniMax 用国际站价折算（0.56 / 0.91 元/秒 vs 国内 0.50 / 0.80，差 12% / 14%） | 单源消费的必然代价：只消费 LiteLLM 就拿不到国内刊例价。文案注明"国际站刊例价 ×7.0" |
| 兜底行 | **取消全局兜底行**（`providerId:'' / modelId:''`） | 一条全局单价会把 2.5 算成 2.0 的价，正是要消灭的那种谎。未知模型走既有的"no price row"分支，报价留空并提示可自行加行 |
| 范围外 | 不做官方页抓取、不做自建 `prices.json`、不做模型目录（§15 第 9 条）远端化 | 本轮只解决金额估算的来源；目录过期另案 |

### 21.2 上游事实（2026-10-21 实测，供实现时对照）

- 地址 `https://raw.githubusercontent.com/BerriAI/litellm/main/model_prices_and_context_window.json`：2.97 MB / 4244 条，其中 `mode: 'video_generation'` **85 条**（过滤后 51 KB）。上游一天多次提交（Price-Sync 机器人）。
- 响应头带 `etag` 与 `cache-control: max-age=300`，**但不含 commit sha** —— 溯源只能用 `ETag` 前 8 位 + 抓取时间，或额外打一次 `api.github.com`（匿名 60 次/小时，不做）。
- 键形如 `<namespace>/<model>`；`model` = 第一个 `/` 之后的全部内容。**我们的预设模型 id 与上游 model 段逐字相同**（`doubao-seedance-2-5-260628`、`MiniMax-H3`、`sora-2`…），只有 namespace 不同（我们叫 `ark`，上游叫 `volcengine`）。
- 单价字段：`output_cost_per_second`（基础键）+ `output_cost_per_second_{480p,720p,1080p,4k,768p,2k}`。**基础键精确等于 720p（Seedance 全部）/ 768p（MiniMax 两款）**，实测逐条比对。
- 字段别名：`openai/sora-2` 用 `output_cost_per_video_per_second`（多一个 `per_`），语义与 `output_cost_per_second` 相同；该条还带 `deprecation_date: 2026-09-24`。
- 元数据可信：`metadata.comment` 写明"Ark 按输出 token 计费，token = 宽×高×24×秒÷1024，1280×720 是 21600 tokens/s；刊例 480p/720p 70 元/百万、1080p 77 元/百万；按 7.0 汇率折美元"。按此反推，误差为 0（见 21.3 的对照表）。
- 覆盖：8 个预设模型命中 **6 个**；缺 `doubao-seedance-1-0-pro-250528` / `-fast`（退休中）。
- 不编码"带视频输入"的折扣档（2.5：70 → 42 元/百万），也无法编码"create 时算不出来"的输入素材费用（MiniMax 超出 5 张后 $0.04/张）。

### 21.3 归一化规则（上游 → `PriceTable`）

**第一步，过滤**：只保留 `mode === 'video_generation'` 的对象条目。

**第二步，映射 namespace**（按当前供应商的协议，不猜）：

| 我们的协议 | 允许的 namespace | 计价单位 |
|---|---|---|
| `ark-seedance` | `volcengine` | `token` |
| `minimax-video` | `minimax` | `second` |
| `generic-openai-videos` | 任意 namespace，但**同一 modelId 出现多个不同价时跳过** | `second` |

不按"modelId 后缀全局匹配"：`fal_ai/bytedance/seedance-2.5/text-to-video` 这类网关条目与我们无关，且可能和直连价差一倍以上（上游 `fal_ai` 2.5 是 $0.473/s，`volcengine` 是 $0.216/s）。

**第三步，展开分辨率**：把 `output_cost_per_second_<tier>` 每个后缀展开成一行；`output_cost_per_second`（或别名）落到该模型的**基础档**（`ark` → `720p`，`minimax` → `768P`）。档名比较一律**忽略大小写**（我们预设写 `768P`，上游写 `768p`）。

**第四步，单位换算**：

```
second 行：pricePerUnit = usdPerSecond × 7.0
token  行：pricePerUnit = usdPerSecond × 7.0 ÷ tokensPerSecond(tier)
           tokensPerSecond = 宽 × 高 × 24 ÷ 1024
```

宽高**优先取上游该模型该档的 16:9 帧**（`provider_specific_entry.volcengine_video_frames`），取不到再用名义档位。这一步不能一律用 `ARK_PIXELS_16_9`：**480p 两种模型不一样** —— 2.0 是 864×496（10044 tok/s），2.5 是 854×480（9608 tok/s）；用同一个几何去反推 2.5@480p 会得到 66.96 元/百万而不是 70.00（差 4.4%）。

反推结果与官方刊例价对照（实测逐条，单位元/百万 token）：

| 模型 | 480p | 720p | 1080p | 4K |
|---|---|---|---|---|
| Seedance 2.5 | 70.00 | 70.00 | 77.00 | — |
| Seedance 2.0 | 46.00 | 46.00 | 51.00 | 26.00 |
| 2.0 Fast | 37.00 | 37.00 | — | — |
| 2.0 Mini | 23.00 | 23.00 | — | — |

**第五步，行结构与匹配**。`PriceRow` 增加可选 `resolution?: string`（空 = 任意分辨率）。匹配规则在现有"最精确胜"上加一档：

- 查询的分辨率：`params.resolution`；为空时**按基础档查询**（`token` → `720p`，`second` → `768P`），并在报价文案里注明"未记录分辨率，按 720p 估算"。
- 资格：`row.resolution` 为空，或与查询值忽略大小写相等。
- 得分：`providerId` 命中 +2、`modelId` 命中 +1、`resolution` 命中 +1；最高分胜，同分时**用户行胜远端行**。

**第六步，表头**：`currency: 'CNY'`；`pricedAt` = 抓取日期（语义从"取价日期"放宽为"快照日期"，文案相应改成"价格快照"）；`source` = `litellm main etag:<前8位> fetched <ISO 时间> · 国际站刊例价 ×7.0 · 无视频输入档`。

**输出形状**（一个模型的样例，实际由归一化函数生成）：

```
{ providerId: '', modelId: 'doubao-seedance-2-5-260628', unit: 'token', resolution: '720p',  pricePerUnit: 0.00007 }
{ providerId: '', modelId: 'doubao-seedance-2-5-260628', unit: 'token', resolution: '1080p', pricePerUnit: 0.000077 }
{ providerId: '', modelId: 'MiniMax-H3',                  unit: 'second', resolution: '768P', pricePerUnit: 0.56 }
{ providerId: '', modelId: 'MiniMax-H3',                  unit: 'second', resolution: '2K',   pricePerUnit: 0.91 }
```

**内置快照**（`DEFAULT_PRICE_TABLE` 改成同一函数的产物，不再是手写两行）：上表四款 Seedance 的 token 行 + `MiniMax-H3`（768P 0.56 / 2K 0.91）+ `MiniMax-H3-Max`（480P 0.35 / 768P 0.56）+ `sora-2`（0.70，已弃用仍保留）。`pricedAt: '2026-11-26'`。

**复核：2026-11-26 核过一次，数值一行没变。** 按当天 feed（`etag:0d9b9394`）把 9 个预设模型归一化，得到的正是这 16 行、与 2026-10-21 的快照逐行相等，所以这次只动 `pricedAt` 与 `source` 里的 etag/时间，不动任何单价；`fixtures/litellm-video-sample.json` 同步换成同一次抓取的正文（键集与原来那 13 条一致，新增的只有 fal 1080p 与 runway 4K 两个网关档位，不进快照）。重新复核的做法（不联网跑测试，只手动核一次）：GET 一次价目文件 → 取 `fixtures/litellm-video-sample.json` 里那些键的当天条目 → 跑 `normalizeLitellm` → 用预设 model id 过滤 → 与 `DEFAULT_PRICE_TABLE.rows` 比 `toEqual`。**数值有变**就改快照并同步 §21.2 与 §21.8 的对照数字；**没变**只改 `pricedAt` 与 `source`——别为了让日期变新去改数，也别为了不改数就把日期留着。

### 21.4 抓取与缓存

- 配置新增两项：`priceSourceUrl`（默认上面那个 raw URL，**空串 = 关闭远端**）、`priceRefreshHours`（默认 24；`0` = 只在 `apply` 时抓一次）。
- 时机：`apply` 之后**异步**抓一次 → 之后每 `priceRefreshHours` 一次 → 配置若改了就立刻重抓。**任何工具调用路径（`video_status` 的花费/估算）一律读内存快照，绝不同步联网** —— 估算不能因为网络失败而失败。
- 条件请求：带 `If-None-Match`；304 只更新"上次检查时间"，不动价格。超时 8 s（连接）/12 s（总计）；响应体上限 8 MB（上游现 2.97 MB 且在涨）；**不跟随跨 host 重定向**。
- 缓存文件 `$DSH_HOME/dsh-video-forge/price-cache.json`：

```
{ "version": 1, "url": "<抓取的地址>", "etag": "<ETag 原值>",
  "fetchedAt": "<ISO>", "checkedAt": "<ISO>",
  "table": { "currency": "CNY", "pricedAt": "...", "source": "...", "rows": [...] } }
```

缓存里存的是**归一化后的表**，不是上游原文：上游 3 MB 不落盘，且 schema 变了也不影响已缓存的数据。写入用原子写（同台账）。

### 21.5 校验：拒绝而不是猜测

远端 JSON 是**数据**，不是配置，更不是指令。整份校验通过才采纳，否则整份丢弃、保留旧表：

| 检查 | 阈值 / 规则 |
|---|---|
| 顶层 | 必须是 `Record<string, object>`；条目数 > 0；解析失败、非对象、数组 → 丢弃 |
| 条目 | 只认 `mode === 'video_generation'`；缺 `mode` 的条目一律不看 |
| 数值 | `Number.isFinite`、`> 0`；**单位护栏**：token 行 ≤ 0.01 元/token，second 行 ≤ 100 元/秒（防"字段换了单位"这种事故） |
| 行数 | 归一化后 ≤ 5000 行，超出丢弃（2026-11-26 实测 753 行；上限取值的出处见本节末尾第 11 条） |
| 字符串 | modelId ≤ 120 字符、resolution ≤ 16 字符；含控制字符的条目丢弃 |
| 匹配 | 归一化后**至少一行能对上当前已配置的模型**，否则视为无效（表整体不可用） |
| 未知字段 | 忽略，不报错（上游天天加字段） |
| 联动 | 价格数据**只能影响价格**：不得改变 provider 列表、地址、端点、开关、并发数 |

`priceSourceUrl` 允许改，但默认只放行 `raw.githubusercontent.com`：改到别的 host 时，配置卡给一行提示（不阻塞）。URL 里不许带凭据（`user:pass@`、query 里像 token 的键）。

### 21.6 降级阶梯、失败行为与呈现

有效价格表的合成顺序（越靠左越优先）：**用户手写行 > 远端最新 > 缓存 > 内置快照 > 无**。任何一层为空都往下走；全部为空时不给金额，只给"无法估算"。

| 状态 | `video_status` 增补的 `priceSource` | 金额 |
|---|---|---|
| 远端成功 | `{ kind:'remote', url, fetchedAt, ageDays:0 }` | 给 |
| 304 / 网络失败但有缓存 | `{ kind:'cache', url, fetchedAt, ageDays:N, lastError? }`，N ≥ 7 时文案标"已过期 N 天" | 给，标注旧 |
| 从未成功 | `{ kind:'bundled', pricedAt, note:'内置快照，可能过期', lastError? }` | 给，标注 |
| 远端关闭且无缓存 | `{ kind:'none' }` | **不给金额**，说明"未配置价格来源" |

**失败时的具体行为（逐条定死）**：

1. **失败原因必须可见**。`priceSource.lastError` 记最后一次失败的一句话（`timeout` / `HTTP 404` / `not JSON` / `0 rows matched` / `guard: 120 元/秒` / `feed grew past the 5000-row ceiling (753 rows)`），`video_status` 原样带出。否则"金额偏低"和"刚改过 URL 写错了"在用户眼里没有区别。
2. **抓不到价格不影响任何非金额功能**。生成、去重、盯守、取消、导出、面板、台账**全部照常**；受影响的只有 `video_status` 的 `cost` 汇总与 `estimate` 估算。这是硬边界：价格是"附加信息"，不是运行前提。
3. **重试退避**：失败后 5 min → 30 min → 2 h → 6 h（封顶），成功后回到 `priceRefreshHours`。不因失败而缩短周期轰炸下游，也不一次失败就等到明天（用户改完 URL 能较快看到结果）。
4. **缓存没有过期上限，永不自动丢弃**。价格"旧"永远优于"没有"，只在 `ageDays ≥ 7` 时在金额旁标"已过期 N 天"。删缓存的唯一途径是用户删文件或改 `priceSourceUrl`。
5. **缓存损坏按无缓存处理，但不静默删文件**：JSON 解析失败、`version` 不认识、行校验不过 → 本次忽略该文件、落到内置快照、`lastError: 'cache corrupt'`，文件保留供诊断。远端抓取成功后原子覆盖。
6. **启动时序**：`apply` 时**同步读缓存**（小文件，毫秒级）、**异步**抓远端。所以启动后第一次问花费，拿到的是缓存或内置快照，不会是"没有价格"；远端结果到达后自动换表，无需重启。
7. **历史任务按当前有效表重算**（沿用现有实现）：远端价格一更新，所有已结算任务的估算金额随之变化，总额会漂移。这是有意的取舍——台账只存**用量**、不存单价，任何时刻都只有一份价格口径。代价是"上周问是 82 元、这周问是 79 元"。缓解：所有金额都带 `pricedAt`（快照日期）。
   - **结算时不冻结单价（用户决定，2026-10-21）**：台账不加 `billing.pricePerUnit`，历史金额永远跟着当前价格表走。理由：台账的职责是记录供应商报告的用量，冻结单价把"当时的估算"变成一列看起来精确、实际仍是猜的数字，等于给估算多一层假精度；真要按历史口径对账，应该去供应商控制台，不是看这里。**这条决定同时否掉了"金额可对账"的期待**——插件给的是口径一致的相对量，不是账。

所有金额文案保留既有的"估算，以供应商账单为准"，并追加口径：`国际站刊例价 ×7.0 · 无视频输入档`。`unknown` 用量（供应商 7 天窗口过期）继续单列，不按 0 计。

### 21.7 与现有代码的接缝（实施清单，已全部落地）

| 位置 | 改动 |
|---|---|
| `src/prices.ts` | `PriceRow.resolution?`；`unitPrice()` 加分辨率维与基础档回落；`DEFAULT_PRICE_TABLE` 换成快照；新增纯函数 `normalizeLitellm(json, fx)`（不碰网络，便于表驱动测试） |
| 新文件 `src/price-source.ts` | 抓取 + 校验 + 缓存 + 定时刷新 + `effectiveTable()` 合成；不依赖 `ctx.tools`，便于单测注入 `fetch` |
| `src/config.ts` | `priceSourceUrl`、`priceRefreshHours`；`priceTable.rows` 默认改为 `[]`（空 = 不覆盖），避免"默认值变成永远压过远端的用户行" |
| `src/settings.ts` / `operations.ts` | `summarizeCost` / `estimateGeneration` 改用 `effectiveTable`；`CostSummary` / `GenerationEstimate` 增补 `priceSource`；`summarizeCost` 的匹配带上 `task.params.resolution` |
| `test/prices.test.ts` | 新增归一化表驱动用例（含 480p 双几何、别名、缺档、歧义跳过、护栏拒绝） |
| `fixtures/` | 一份上游裁剪样本（不联网） |

**一个必须一起想清楚的点**：token 价与 token 估算必须用**同一份几何**。两者一改都改的话，`估算金额 = 秒数 × 每秒价` 恒成立（几何只影响报出去的 token 数）；只改一边则 2.5@480p 会多算 4.4%。`estimateArkTokens()` 目前用写死的 `ARK_PIXELS_16_9`，应改为从快照取该模型该档的帧，取不到再回落常量。

### 21.8 测试策略（全部离线，已按此实现）

1. **归一化**：用裁剪样本断言 21.3 的对照表（70.00 / 46.00 / 77.00 / 51.00 / 26.00 / 37.00 / 23.00 与 0.56 / 0.91 / 0.35），容差 1e-6 相对误差。
2. **几何**：同一份样本里 2.0@480p 用 864×496、2.5@480p 用 854×480，断言两条反推都等于刊例价。
3. **匹配**：分辨率命中 > 模型命中 > 兜底；查询分辨率为空按 720p/768P；用户行压过远端行。
4. **校验**：顶层是数组、条目全缺 `mode`、单价为负、单价 0.5 元/秒（超 second 护栏不触发，但 500 元/秒触发）、行数超限、modelId 超长、URL 带 `user:pass@`。
5. **降级**：首次失败 → bundled；成功后失败 → cache + ageDays；304 → 价格不变、`checkedAt` 变。
6. **绝不联网**：单测注入假 `fetch`；真网络只在 §13 的隔离实例里手工验证一次，验证后 `close --all`。
7. **对账（可选，人工/发布前）**：把反推值与官方刊例价比对，差 > 5% 视为上游改了换算口径，人工看一次。

### 21.9 风险与已知缺口

- **上游 schema 漂移**：每天多次提交，字段可能改名。缓解：整份校验 + last-good 缓存 + "对账可比对"；最坏退到内置快照并标注。**不钉 commit 是有意的取舍。**
- **国内可达性**：`raw.githubusercontent.com` 在国内容易失败。本轮只留 `priceSourceUrl` 可改（可换 jsDelivr 或 npmmirror，两者 2026-10-21 实测均可达），不预置。
- **下载量**：每天约 3 MB（按 24 h 一次）；2026-11-26 实测正文已到 5.2 MB。上游若长到 8 MB 以上会被上限拒绝，届时需要换更小的上游或加过滤代理。**实测先撞上的是行数上限（500 → 5000，见 §21.5 备注 11），不是这个字节上限**：两个上限各自独立，任何一个过时都会让整表被拒、退回旧缓存。
- **无 commit sha**：溯源只能用 `ETag` 前缀 + 时间，无法从响应头证明"这是哪次提交"。
- **精度损失（接受，不修）**：s2v（参考视频）按无视频输入档估算，会高估约 65%；汇率若被上游从 7.0 改掉，元/百万 token 会随之漂移；480p 几何在 2.0 与 2.5 之间不一致带来 <5% 的结算偏差。
- **国产价差**：MiniMax 国内刊例比国际站折价低 12% / 14%，本设计选择国际站，国内用户看到的估算偏高。
- **未计入的计费项**：MiniMax 超额输入图（$0.04/张）、方舟的参考素材计费；`generic-openai-videos` 的按次计价网关无 `second` 价 → 无估算。
- **与 §15 第 9 条同源**：模型目录仍写死在代码里，远端价格表里有 `模型不存在` 的信号但不负责发现它。
- **历史金额会漂移**：远端价格一更新，已结算任务的估算金额按新表重算（§21.6 第 7 条）。**2026-10-21 用户决定不冻结单价**，所以同一问题在一周内可能得到两个数字是已接受的行为；金额只表示"按当前价格口径的相对量"，不用于对账。

### 21.10 实施记录（2026-10-21，与设计稿的差异逐条列出）

**落地位置**（与 §21.7 的清单一致，只有一处新增文件）：

| 文件 | 内容 |
|---|---|
| [src/prices.ts](src/prices.ts) | `PriceRow.resolution?`；`unitPrice(table, providerId, modelId, unit, resolution?)`（四级：provider +2 / model +1 / tier +1，空 tier 按 `BASE_TIER`，同分按列表顺序）；`estimateArkTokens(…, modelId?)` 用**按模型的 16:9 帧**；纯函数 `normalizeLitellm(payload, { fx })` → `{ rows, skipped, dropped }`；`DEFAULT_PRICE_TABLE` 换成 16 行快照 |
| [src/price-source.ts](src/price-source.ts) | `PriceSource` 类：`loadCacheSync()` / `start()` / `refresh()` / `reconfigure()` / `dispose()` / `effective(userTable)`；`priceSourceUrlProblem()` 纯校验；缓存原子写 |
| [src/config.ts](src/config.ts) | `priceSourceUrl`（默认 raw GitHub）、`priceRefreshHours`（默认 24，0 = 只抓一次）；`priceRow.resolution`；`priceTable.rows` 默认 `[]`；`snapshot()` 把空字符串 resolution 归一成"缺省" |
| [src/settings.ts](src/settings.ts) | `VideoForgeSettings.priceSource?: { url, refreshHours, info }`（可选，所以测试与精简组合不受影响） |
| [src/index.ts](src/index.ts) | `apply` 里同步读缓存 → `prices.start()`；`settings()` 每次合成有效表；`loader/volatile-update` 命中价格两项时 `reconfigure`；`ctx.effect` 里 `dispose` |
| [src/operations.ts](src/operations.ts) | `summarizeCost` 按 `task.params.resolution` 计价并透出 `priceSource`；`estimateGeneration` 用模型自己的帧 + 分档单价；`describeSetup` 增 `priceSource` / `priceSourceWarning` |
| [src/tools.ts](src/tools.ts) | `price_source` 进 setup/cost/estimate 三个 schema 与对应文本行 |
| [fixtures/litellm-video-sample.json](fixtures/litellm-video-sample.json) | 上游真实数据的裁剪样本（13 条，含 2 条非视频条目作过滤用例） |
| [test/prices.test.ts](test/prices.test.ts) / [test/price-source.test.ts](test/price-source.test.ts) | 归一化对照表、几何、匹配、校验、降级、退避、绝不联网（注入假 `fetch`） |

**与设计稿不同的地方（都是实现时才看清的）**：

1. **校验颗粒度分两层**（§21.5 原文只说"整份丢弃"）：结构性问题（不是对象、无 `video_generation` 条目、0 行可用、> 5000 行、与已配模型 0 命中）→ 整份拒绝；**单行数值护栏**（token > 0.01 元、second > 100 元/秒）→ 只丢这一行并计数，`lastError` 不报（否则一个上游错条目会让整份表失效，而护栏本来就是逐值防的）。**每一项结构性拒绝必须有各自的措辞**，因为它们的处理方向完全相反：「行数超限」是自己这边的阈值过时（去量上游、调阈值），「不是 JSON / 没有可用的 `video_generation` 条目」是上游或链路变了（去查 feed 与代理）。把前者报成 `not JSON / no usable price rows`（2026-11-26 之前就是这样）会让人往代理、墙、上游故障的方向排查，而 feed 当时完全正常。
2. **`priceSourceUrl` 为空时连内置快照也不用**（§21.6 的"远端关闭且无缓存 → `none`"按字面实现）：`url === ''` 表示用户明确拒绝远端价格，此时不再拿内置快照顶上；**用户自己写的行仍然生效**（显式意图优于沉默降级）。
3. **"至少一行对上已配置模型"在没配任何模型时跳过**：全新安装 `providers: []`，否则第一次抓取必定被判无效。
4. **重定向**：同 host 最多跟 3 跳，跨 host **拒绝**（不是"不跟但用响应"）——用 `redirect: 'manual'` 自己走，才能判断 host。
5. **抓取超时拆两步**：8 s 等响应头、12 s 总上限（用两个 timer + `AbortController`），因为 `fetch` 本身分不出连接超时与整请求超时。
6. **单价按 8 位有效数字收敛**（`roundPrice`）：上游的美元价本身只到小数几位，反推出来是 `0.000046000000298685786` 这种带噪声的数，不收敛的话每句估算文案里都会原样出现。
7. **480p 默认帧仍是 2.0 的 864×496**（既有常量与 §7.1 的参考点不动），只有 `doubao-seedance-2-5-260628` 覆盖成 854×480；上游 `volcengine_video_frames` 里给了哪档就用哪档，取不到落到档位名义帧（1080p/4k 就走这条）。
8. **内置快照"由同一函数生成"改成"由测试钉住"**：`DEFAULT_PRICE_TABLE.rows` 是字面量，`test/prices.test.ts` 断言它**等于** `normalizeLitellm(fixture)` 里预设模型那部分（逐行、同序）。比在构建期生成常量更不容易悄悄漂移。
9. **顺手修掉一个既有缺陷**：`summarizeCost` 以前把"有用量但没有任何价格行"的组算成 `estimatedAmount: 0`（因为只在累计金额上判断），取消全局兜底行之后这个分支才第一次真的可达；现在按"该组是否有一条真被定价"给 `null`。**未知不能显示成 0。**
10. **"配置卡给一行提示"改在 setup 输出里给**（`price_source_warning`）：`priceTable` 本来就没有浏览器 UI 字段，为一条提示单开一个客户端控件不划算；模型读 `video_status` 就能转述。
11. **实测行数 753 行（2026-11-26），行数上限因此从 500 提到 5000**：2026-10-21 首次实测是 82 行（§21.2 估的"约 40 行"只算了我们那两个 namespace），当时据此判"上限 500 仍宽松"。五周后同一份 feed 已有 524 个 `video_generation` 条目、473 个带价，归一化出 **753 行**，于是**每一次刷新都撞 500 上限、被整表拒绝**，价格表静默停在 2026-11-10 的缓存上（`~/.dsh/dsh-video-forge/price-cache.json` 的 `fetchedAt` 可查）。教训：行数上限是"上游长到多少行"的函数，不是常数——取 5000 ≈ 当前实测的 6.6 倍，仍能挡住"上游换了个不是这个 schema 的文件"（那类文件要么一万行以上、要么 0 行），而真撞上它时 `lastError` 必须说"行数超限"，不能说"不是 JSON"。`generic-openai-videos` 的那批网关行（fal、runway、veo）仍照旧进表，只有用户把中转站的模型 id 配成上游同名时才会被用到。

**证据**：

- `pnpm check`（`tsc --noEmit` + `vitest run`）**524 例全绿**（M6 收尾 489 → +35：`prices` 26、`price-source` 19，其中既有 `cost` 用例改成自带价格表）。连跑三次无抖动。
- **隔离实例实网一次**（§13 配方：`DSH_HOME=/tmp/dsh-video-studio-verify/home`、端口 34781、npm 实包 `@deepseek-ai/dsh@0.2.1-rc.2`、tarball 安装且 `sha256` 与仓库 `lib/index.js` 一致）：
  - 宿主启动后自己写出 `$DSH_HOME/dsh-video-forge/price-cache.json`（14.6 KB、`0600`），`etag: W/"6bb8e1ac…`（比设计时的 `d3ac3440` 新，上游确实在几分钟级更新）、`fetchedAt 2026-10-21T03:00:07Z`、**82 行**。
  - 把这份**真缓存**用 `PriceSource.loadCacheSync()` 读回（`kind: 'cache'`，不碰网络）：`doubao-seedance-2-0-260128 @1080p = 0.000051`、`doubao-seedance-2-5-260628 @480p = 0.00007`、`MiniMax-H3 @2K = 0.91`；别名模型 `fixture-model` 查价返回 `null`（不是 0）。5 秒 720p Seedance 2.5 = 108900 token → **7.623 元**——正是调研阶段预测的 7.62 元，而旧的内置两行会给 3.05 元。
  - 收尾：`kill` 宿主 → `lsof -iTCP:34781` 为空、`ps` 无孤儿；用户的 3080 实例 `GET /` 仍 401，**全程未被写入**。

## 22. 提示词 skill 与按模型拆的参考文档（2026-11-17）

**触发**：用户问"能不能集成一个视频生成提示词优化的 skill"，并点名先做 MiniMax H3。H3 的官方写法不是"主体 + 动作 + 运镜"那种散文：它有固定字段名、`[Shot N]` 时间轴、图生视频的固定指令行、`<d>` 对白标签、运镜三维（类型/幅度/速度）。把这一段塞进 `video-prompting` 的通用正文，会把它从 43 行推到 300 行以上，而不用 H3 的人每次都要付这份上下文。

**决定（用户拍板）**：只做提示词 skill，能力缺口单独立项；形态上要"指令形式"，即 `/video-prompt` 这样的命令。

### 22.1 结构

| 文件 | 角色 | 谁读 |
|---|---|---|
| `assets/skills/video-prompting.md` | 通用结构、时长画幅、供应商差异、改写契约（`/video-prompting` 命令的正文） | 模型自动 + 用户 `/video-prompting` |
| `assets/skills/prompting/minimax-h3.md` | H3 原生格式规范：三段字段、固定指令行、时间轴、运镜表、参考标签、负向清单、示例 | 模型按需 read，不进 skill 列表 |

`src/skills.ts` 里 `video-prompting` 的 `userInvocable` 从 `false` 改为 `true`。

**命令入口没有另立一个 skill**：DSH 的 `SKILL_GESTURE`（`packages/skill/tool-skill/src/index.ts:429`）用 `/(^|\s)\/([a-z0-9]+(?:-[a-z0-9]+)*)(?=\s|$)/g` 扫用户消息里的 `/name`，命中后取 `ctx.skills.get(name)`，只认 `userInvocable` 的那条，并把渲染后的正文追加成 injected instructions。斜杠后面跟着的文字仍然留在原 user 消息里，所以就是命令参数。也就是说**命令名 = skill 名**，要 `/video-prompt` 就得把 skill 改名或再加一条同正文的 skill——两条描述都会常驻会话目录，模型还要在两条路由描述之间做一次无意义的区分。权衡后保留 `video-prompting` 这个名字，命令就是 `/video-prompting`。

### 22.2 参考文档不进 skill 列表

`assets/skills/prompting/` 只是打包目录（`package.json#files` 已含 `assets`），不是 `SKILLS` 数组里的条目。模型拿到的 `<skill_resources>` 会给出 skill 基目录，正文里写清"目标模型是 H3 时必须先读 `prompting/minimax-h3.md`"，读的动作走通用 read 工具。这样 H3 规范的成本只在真用 H3 时发生。

代价：`test/guide-consistency.test.ts` 原来只 `readdir` 顶层，移到子目录的正文会掉出扫描范围。已改成就地递归的 `skillBodies()`，断言不变（每个 `video_*` 必须是真工具；`video_export` / `视频工坊` / `workbench` / `工作台` 不得出现）。

### 22.3 与官方资料的对应关系

- 规范来源：`github.com/MiniMax-AI/MiniMax-H3` 的 `skills/h3-prompt-writing/`（main 分支 2026-10-28，`199b7d0`），以及 <https://platform.minimax.cn/docs/api-reference/video-generation-v2-create>。仓库没有 LICENSE 文件，所以 `minimax-h3.md` 是自己重写的规范摘要加自写示例，没有拷贝官方正文。
- H3 家族的硬事实按官方写进参考文档：原生 32 kHz 立体声、11 种对白语言、单 text ≤ 7000 字符、H3 768P/2K 与 4–15 s、H3-Max 480P/768P 与 5–15 s、`extra.prompt_expansion_mode`（disabled/balanced/quality）。
- 参考模式（`<Subject N>` / `<Picture N>` / `<Video N>` / `<Audio N>` + 六段结构）只写插件真能用到的那部分：只送参考图，所以只解释 `<Subject N>` 与 `<Picture N>`，并明确说插件不送参考视频与参考音频。
- 官方那套是给开源模型推理写的。插件的 `text` 字段是否原样吃这套结构，**没有实测**。参考文档末尾写明了这一点，并要求首次实跑做 A/B，结论回写本文。

### 22.4 证据与未做

- `pnpm check`：36 个测试文件、**525 例全绿**（改了 `test/skills.test.ts` 的 userInvocable 集合，新增一例"命令契约与参考文档可达"；`test/guide-consistency.test.ts` 改成递归扫描，用例数未变）。
- **首次真实生成（2026-11-17，`v-20261117-0002`）**：用 `/video-prompting` 现场改写的一段"沙丘风光"（三段字段齐全、无切点、单镜头）走 `video_generate` 提交给 `minimax/MiniMax-H3`，768P / 16:9 / 5 s，成功出片 `renders/dune-sea/v001.mp4`。结论：
  - **三段字段被原样接受**，没有报错也没有被截断；成片带 AAC 32 kHz 立体声音轨（`overall_soundscape` 与 `non_diegetic_music` 确实进了音频链路），h264 24 fps、5.167 s、1344×768。
  - 听话的部分：构图与主体（单一沙海 + 黑色粗野主义巨构）、`pedestals up with small amplitude at slow speed`（5 秒内景别确有抬升）、负向清单（无文字、无飞鸟、无眩光）。
  - 没听话的部分：沙色偏金黄而非 `ochre-ash`；"远处沙幕贴着地表移动"没有出现；巨构读作"立碑"而不是"半埋入沙"。这三项都是形容词密度高、缺少可数锚点的地方，符合"负面清单比形容词管用"的判断。
  - 只是单臂，还不是 §22.3 要求的 A/B（同一需求再写一版散文做对照）。所以"官方格式比散文更听话"这个结论**仍然没有证据**。
  - 附带一条工具事实：`MiniMax-H3` 必须显式传 `resolution`，不传直接报 `model "MiniMax-H3" requires resolution; MiniMax documents no default`；`16:9` 实际落到模型自己的 1344×768（1.75:1），不是精确的 1365×768。
- **同一段提示词跨供应商对照组（2026-11-17，`v-20261117-0003`）**：把上面那段 H3 三段格式的提示词**一字不改**交给 `ark/doubao-seedance-2-5-260628`（720p / 16:9 / 5 s，t2v），成功出片 `renders/dune-sea-ark/v001.mp4`。结论：
  - ARK adapter 把 prompt 原样塞进 `content[0].text`（`src/providers/ark-seedance.ts:59`，`buildArkContent`），插件不做任何改写，`sentPrompt` 仍是 `null`。所以"H3 格式能不能喂给别家"这个问题在插件侧没有闸门，只看厂商接不接受——1 100 字符的文本 ARK 收下了，没有报错。
  - 这一版在**风格保真**上反而比 H3 更接近需求：沙色是灰褐而不是金黄；"贴着地表移动的沙幕"真的出现了（背景一条横贯画面的沙墙）；巨构读作独立的黑色板状碑。`pedestals up` 同样执行了。
  - 参数面差异：Seedance 精确落在 1280×720（1.778:1），H3 落到 1344×768（1.75:1）；两家都是 h264 24 fps + AAC 32 kHz 立体声，Seedance 音频更响（mean −29.7 dB vs H3 −37.0 dB）。
  - 成本面：Seedance 2.5 这条 108 900 token（5 s / 720p），按 70 元/M token ≈ **¥7.6**；同一条 H3 768P 按 ¥0.50/s ≈ **¥2.5**。同样的字，三倍价，换来的是运镜与沙幕的执行度。
  - 判断：三段字段名对 Seedance 是死词（它当普通散文读），真正起作用的是里面的具体描述与负向清单。所以 `assets/skills/video-prompting.md:53` 补了一句"照抄能出片，但建议抹掉字段名合成一段"。
- **未做**：隔离实例里 `/video-prompting` 的真实触发没有跑（命令识别逻辑简单，风险低，但按 §13 的纪律该在隔离实例里点一次）。留到下次动技能正文时一起做。
- **能力缺口（单独立项，不混入本次）**：① `MINIMAX_MODELS` 只注册 H3 与 H3-Max，缺 H3-Highspeed / H3-Lite；② presets 注释里 `generateAudio: false` 与"两家都没写音频开关"的判断和官方"H3 原生立体声"不符；③ 方舟 `buildArkContent` 只有三种图片 role，没有 reference_video / reference_audio。

## 23. 教学视频路线（2026-11-20 起，已实现）

在线模型生成之外的第二条制作路线：旁白驱动的教学视频（3b1b 式数学动画 + 幻灯片讲解）。完整规划写在 [`docs/TEACH-VIDEO.md`](TEACH-VIDEO.md)，本节只记与本设计文档其余各节的接口。

**已定决策**（用户 2026-11-20 拍板）：Manim CE 与 reveal.js 两个画面引擎同片混用；时间轴权威是音频，逐句 TTS 出词级时间戳；语音走火山/豆包，复刻音色未开通，先用系统音色；HTML 出帧用 Playwright 实时录屏并按句分段；`storyboard.yaml` 是唯一手写入口；集成形态是插件加工具加中文 skill，与在线生成路线共存；首个真验收是 3 分钟混合样片。

**与既有各节的接缝**：

- §4 工具面：新增四个工具，副作用同样只写 `operations.ts` 一份。**命名要用 `video_teach_*` 前缀**，因为 `test/guide-consistency.test.ts` 用 `/video_[a-z_]+/` 扫 skill 正文并要求命中真实工具名，`teach_video_*` 会被扫成不存在的 `video_*`。
- §6 长任务：教学渲染是分钟的本地任务，同样挂 `ctx.jobs`，同样可被 `job_kill`。
- §9 产物与播放 / §17.2 落点：成片复用 `destination.ts` 的 `renders/<shot>/vNNN.*` 与旁描述文件，不自拼路径。
- §17.1 工作区写入：沿用既有纪律，读与小文本写走 `ctx.fs`，二进制用 Node `fs` 在同样的检查之后写。
- §19 视频面板：面板行的唯一来源是 `operations.listTasks`（台账）。本地渲染的片子要出现在面板，就必须有一条台账行，因此 `VideoTask` 需要一个显式的来源标记（方案 A：`origin` / `provider: 'local'` 哨兵），并在所有 `adapterFor` 调用点先判它。三个方案与取舍见 `TEACH-VIDEO.md` §8。
- §22 skill 结构：新开一个 `teaching/` 参考子目录，做法与 `prompting/` 相同。

**新增的外部依赖**（本机实测 2026-11-20）：ffmpeg 9.0.2 与 python3 3.11.12 现成；**Manim 与 LaTeX 未安装**；Playwright 浏览器已有缓存。**子进程这一步与当时的计划不同**：原定"正路是宿主的 `ctx.subprocess`"，落地时用的是 `node:child_process` 的 `spawn`（`src/teach/ffmpeg.ts` / `manim.ts` / `probe.ts`），`inject` 表里因此没有 `subprocess`。这个偏离让"插件不声明 `shell` 能力"的旧判断变得含糊（代码能起子进程，但 manifest 没声明），要做通用化时一并重估，见 §16.8。外部可执行仍按可选依赖判定（缺失时动手前拒绝，不静默降级）。

**第二轮问答补定（2026-11-20）**：面板集成选方案 A（台账加显式来源标记，本地成片上面板）；Manim 走本机 pip、LaTeX 用 BasicTeX + `tlmgr`，插件只检查外部可执行是否齐备；TTS 鉴权两种都支持（豆包 appid + access token，或 Ark 单一 API Key），按配置显式选类型。

**第三轮定（2026-11-20）**：预置音色确认可获取——火山的音色表是静态清单、没有公开的列音色接口，`www.volcengine.com/docs/6561/1257544` 是 SPA 抓下来只有壳，但同一 doc id 在 `docs.volcengine.com` 上是服务端渲染全文（实测 5.5 MB、8 张表、去重 601 个 `voice_type`，中文 180 个），所以插件内置精选清单、整表刷新做成可选手动动作；默认音色取「流畅女声 2.0」`zh_female_liuchangnv_uranus_bigtts`，男声备选「儒雅逸辰 2.0」。样片选题定 π²/6。四个工具命名定 `video_teach_*`（不动 `guide-consistency` 测试）。发布节奏定"样片跑通后再发"，届时 README 的 Requirements 要写清 `python3` / `ffmpeg` / `latex` 与 Manim 安装方式。

**第四轮实测（2026-11-20）：现有的 `ARK_API_KEY` 做不了 TTS。** 这把 key 对标准 Ark 有效（`GET /api/v3/models` 200，但模型域里没有 speech 类），`/api/v3/audio/speech` 与 `/api/v3/tts` 都是 404；把它发给 Agent Plan 的 TTS 网关 `openspeech.bytedance.com/api/v3/plan/tts/unidirectional` 得到 `45000010`（网关转给 Ark 校验后 401，说明它不是 plan 专属 key），换 `seed-tts-1.0` 得到 `45000030 requested resource not granted`。语音合成不在标准 Ark 统一 API 里，是单独产品线：要么 Agent Plan 专属 API Key，要么豆包语音的 appid + access token。插件里必须做成独立供应商条目，`authRef` 不能指向 `ARK_API_KEY`。证据表在 `TEACH-VIDEO.md` §10.2。

**第五轮实测（2026-11-20）：TTS 通了，用的是 `ARK_VOICE_API_KEY` + 非 plan 端点。** `POST https://openspeech.bytedance.com/api/v3/tts/unidirectional`，请求头 `X-Api-Key: $ARK_VOICE_API_KEY`、`X-Api-Resource-Id: seed-tts-2.0`，响应是 NDJSON（音频在 `data` 的 base64，末行 `code 20000000`）。**字级时间戳靠 `audio_params.enable_subtitle: true`**（布尔，传 `2` 报 unmarshal 错误），打开后每句带 `sentence.words[]`，每字有 `word` / `startTime` / `endTime`（该句音频内的秒）/ `confidence`，因此不需要 ASR 对齐。三个坑：响应里会混一条 `text` 为全文累积、`words` 为空的句子（必须跳过）；标点会并进相邻词，字符数≠词数；句尾有约 0.5 s 静音，段长取音频真实时长而非末词 `endTime`。2.0（uranus）候选音色全部直接可用，1.0（mars）音色配 `seed-tts-2.0` 报 `55000000 resource ID is mismatched with speaker related resource`。插件里语音是独立供应商条目，`authRef = ARK_VOICE_API_KEY`。完整证据与请求示例在 `TEACH-VIDEO.md` §10.2。

**M0/M1 已落地（2026-11-20 实测）**：`src/teach/` 下六个模块（storyboard / voice / slides / manim / ffmpeg / pipeline）。实测一句旁白 4440 ms，录屏段与整片都是 4433 ms（差 7 ms，验收线 50 ms），Manim 段重定时后 4032 ms、超长 0 ms。四个由实测逼出来的决定：cue 支持短语（中文 tokenizer 是单字词）、段短于音频必须用 `tpad` 补而不只靠 `fps`、concat 清单要落文件（`-i -` 不成立）、录屏走 CDP `Page.startScreencast`（`playwright-core@1.61.1` 没有 `page.screencast`）。工具链最终是 **TinyTeX** 而非 BasicTeX：brew 的 basictex 无 `dvisvgm` 且 `tlmgr` 需 root，brew 的 dvisvgm 会拖 5GB texlive。明细在 `TEACH-VIDEO.md` §13。

**工具化已落地（2026-11-20）**：四个工具 `video_teach_plan` / `narrate` / `render` / `export` 注册在 `src/teach/tools.ts`，`src/index.ts` 在 `registerTools` 之后接入；四份中文 skill 随包注册（`video-teach-storyboard` 可作 `/` 命令）。工具层只做 schema、散文与拒绝，动作全在 `pipeline.ts`，与 §4 的分法一致。五条拒绝在离线测试里钉住（只读/权限未知、路径逃逸、缺语音凭据、未知句子 id、缺前置步骤）。`guide-consistency` 测试扩为扫 `src/tools.ts` 与 `src/teach/tools.ts` 两个文件，并发现 skill 正文里 `video_teach_*` 通配写法会被扫成不存在的 `video_teach_`，正文只写具体工具名。`pnpm test` 590 passed / 6 skipped，`pnpm run build` 通过，打包产物可直接 import。明细在 `TEACH-VIDEO.md` §15。

**台账与面板已接（2026-11-20）**：`VideoTask` 加 `origin?: 'provider' | 'local'`（缺省读作 provider，旧行不受影响），判断收敛成 `isLocalRender()`；`recordLocalRender()` 在成片落盘后写行（`provider: 'local'`、`protocol: 'local-render'`、`model: 'teach-video'`、`providerTaskId: null`、`status: 'succeeded'`、workspace 形状的 `location`）；`TaskRow` 加 `origin`，面板按既有 `placementOf`/`toneOf` 就把它当工作区内的成片显示，**客户端代码零改动**。所有按 provider 取适配器的路径先判 `isLocalRender`：对账的两处过滤跳过、`video_cancel` 拒绝并说明无物可取消、成本汇总按无 `billing` 的既有规则天然跳过。`README` 与 `README.zh-CN.md` 的 Requirements 与工具表补上了外部可执行、Manim/TinyTeX 装法与四个工具。测试 `test/teach-ledger.test.ts`（6 例）；`pnpm test` 596 passed / 6 skipped，构建通过。

**隔离实例已验收（2026-11-20）**：`dsh plugin --profile web add <repo>`（profile 名必须是宿主实际启动的那个）→ `dsh web --port 34798`，插件面板接口 `GET /video-forge/api/overview?token=…` 返回 `ok:true` 且 `outputRoot` 落在 `/tmp/teach-verify/home/dsh-video-forge/outputs`，说明打包产物在真实宿主里加载、`apply()` 跑完（四个工具与四份 skill 就在这段注册代码里），真实 `~/.dsh` 未被触碰。

**3 分钟混合样片已产出（2026-11-20）**：`fixtures/teach/sample/`（19 句 / 876 字 / 16 个 fragment / 1 个 Manim 场景），live 测试实测旁白 174 264 ms → 成片 174 233 ms（差 31 ms），1920×1080、3.0 MB、25 段，整条管线 202 s。这是 M5 的真验收：稿子→音频→画面→成片在仓库内可复跑。

**合并合成与标点停顿（2026-11-20，按用户试听判定）**：默认 `merge: 'auto'`，相邻且被选中的句子合并成一次 TTS 请求（用 `。` 连接，字符偏移映射回各句），`merge: 'none'` 保留逐句请求。停顿由句末标点决定（`。` 400 ms / `？！` 480 ms / `，、；` 170 ms / 无 120 ms），取 `max(语音气口, 标称值)`；上一版统一裁到 180 ms 正是“断句处停留不足”的直接原因。切段边界改为「下一句首词」，停顿留在段内；`speech_rate` 固定为整数并在本地校验。新增 `test/teach-narration.test.ts`（20 例，含 ffmpeg 实测裁切与补静音）。明细在 `TEACH-VIDEO.md` §19。人工复核项：句间停顿是否够、语气是否还漂。

**Manim 可选（2026-11-20）**：教学路线的依赖分三档——`ffmpeg`/`ffprobe` 必需，Chromium 仅幻灯片段需要（永不阻塞），`python3`/`manim`/`latex`/`dvisvgm` 只在稿件有 `engine: manim` 时参与判定；`assessDependencies()` 是纯函数，`video_teach_plan` 与 `render` 在缺依赖时**动手前拒绝**，给出安装命令与「改用 slides」两条出路。纯 `engine: slides` 的工程不装 Manim 也能出片。明细见 `TEACH-VIDEO.md` §20。

**仍未决**：宿主内真的调用一次 `video_teach_*`（需会话与模型，属付费验证）、把样片放进工作区 `renders/` 后在面板里点开看一次；以及只能实测才知道的：长文本上限与并行合成限流、录屏真实丢帧率（目前只跑过单句）、Manim 首渲染耗时（3.8 s，未预热缓存）。逐条列在 `TEACH-VIDEO.md` §11。

**内容与时间线的规则化（2026-11-20）**：`src/teach/rules.ts` 把"每句话都必须带来一次画面变化"落成可执行检查——句子时长 2–8 秒（语速按实测 5 字/秒）、slides 段每句至少一个 cue、fragment 不得超过 deck 实际数量（结构性拒绝）、同一 deck 内跨句递增、平均 ≤8 秒一次变化、一个 Manim 场景只服务一句、场景自身时长应为旁白的 70%–100%。`video_teach_plan` 在花钱前调用它并点名句子 id；`video_teach_render` 渲染后对每个新段抽 4 帧数颜色，flat（≤64 色）/ unchanged（四帧色数相同）作为启发式提示写进返回消息，不失败。没有新增 `video_teach_inspect`：自检已并入 render，export 负责字幕与 deck，独立工具会让"检查哪一版"说不清。细节在 `TEACH-VIDEO.md` §17。

**教学路线的语音凭据与路径进了设置页（2026-11-20）**：新增 `teachVoiceAuthRefDeepseek`（默认 `DEEPSEEK_API_KEY`）、`teachVoiceAuthRefVolcengine`（默认 `ARK_VOICE_API_KEY`）、`teachPythonPath`、`teachTexBinPath`、`teachChromiumPath` 五个 volatile 设置。**一个 provider 一个引用名**：两个语音产品的 key 不同名，单一字段只可能对其中一个正确，而 DeepSeek 是默认路线（2026-11-23 修正）。密钥本身仍走 `ctx.credentials`，配置里只有引用名；解析优先级是设置 → 环境变量 → 自动发现（环境变量是宿主启动的快照，GUI 用户改不动，所以设置必须赢）。设置卡片新增「教学视频」小节（可折叠、默认展开），凭据行只显示掩码状态，路径旁可以「探测这台机器」，数据来自独立的 `GET /video-forge/api/teach`（探测要 spawn Python，不能挂在轮询的 `overview` 上）。

**DeepSeek 官方 TTS 已核实并接为第二供应商（2026-11-20）**：`POST https://api.deepseek.com/v1/tools/tts`，Bearer `DEEPSEEK_API_KEY`，body `{text, voice_id?, format?, filter_markdown?}`，返回 `audio/wav`（24 kHz 单声道）或 PCM；实测 200、1.84 s、`pcm_s16le`。**没有字级时间戳、不能调语速**，所以它只能做整句驱动的画面：`video_teach_narrate` 逐句合成并在 `timings.json` 里写 `voice.timestamps: none`，`video_teach_render` 看到 cue 就直接拒绝并说明原因，绝不猜时刻。计费每万字符 3 元但汉字按 2 字符计，中文实际约 6 元/万汉字，比火山贵。

**教学路线的语音默认切到 DeepSeek（2026-11-20）**：用户盲听 A/B 后判定 DeepSeek 跨句更像同一个人、原样拼接更自然、语速更适合讲解。因此 `DEFAULT_VOICE_PROVIDER = 'deepseek'`、`DEFAULT_VOICE_SPEAKER.deepseek = 'stella'`；停顿策略进代码（`pausePolicyFor`：deepseek `natural` 不补、volcengine `punctuation` 只补不裁）；"无词时间戳"从降级分支升为一等公民——deck 契约加 `teachPage(n)`，一句一页，cue 新增 `at_progress`（0–1 比例 × 实测时长），`at_word` 在 DeepSeek 下解析期即拒绝，`at_progress` 20%–80% 之外与"一句超过 3 个节拍"给 warning。`volcengine` 保留为唯一能做逐词联动的 provider。明细在 `TEACH-VIDEO.md` §21。

**独立验收运行的十个缺陷已处理完（2026-11-20）**：不继承上下文的子智能体照文档从零跑了一遍 DeepSeek 页模式，结论是"能跑通，但默认跑不通"。断流的三个当轮修好（`timings.json` 写读键不一致、CDP `metadata.timestamp` 秒被当毫秒导致句内节拍全丢、默认路线 SRT 空文件却报 word-timed；第二条同时改判了"40 秒冻结"的原归属，真实主因是时钟单位而非版式溢出）。这轮又清掉七个：`plan`/`render` 对 cue 的表述互相反对、依赖报告用裸引用名而非 `voiceAuthRefFor()`（DeepSeek 稿件下报 `ARK_VOICE_API_KEY`）、`assemble: false` + 部分 `sentences` 被 `planSegments` 卡死（现在 `requireAll` 只在拼片时强制，缺段作为 `pending` 报回）、抽帧阈值 64 误报 57 色的合法稀疏帧（阈值降到 16，判据改为"每一帧都没画东西"）、每段首帧闪 deck 首页（先 `teachPage` 并等过场再开录）、页模式 deck 契约只在 render 期才发现（新增 `auditDecks()`：plan 期检查 `teachReady`/`teachCue`/`teachPage`、页数、页内 fragment 数）、`-shortest` 让成片音轨比旁白短 72 ms（去掉，长度取较长流）。同时统一了一条契约：**页模式下 fragment 编号按页从 1 起**（reveal.js 的 fragment 本来就是页内概念，模板的 `teachCue` 现把 `n` 夹在本页 fragment 数内，一次 cue 永不翻页），`fixtures/teach/page-mode/` 随之改编号。`timings` 的写读放回同一模块（`serializeTimings`）并加了往返测试。`pnpm test` 692 passed / 7 skipped，构建通过。细节在 `TEACH-VIDEO.md` §23；仍未做的四条（DeepSeek 真跑一次、GUI 设置页与面板目视、样片按规则返工、听感复核）同处列出。

**语音 key 的配置面修正（2026-11-23）**：教学路线的语音凭据拆成 `teachVoiceAuthRefDeepseek`（默认 `DEEPSEEK_API_KEY`）与 `teachVoiceAuthRefVolcengine`（默认 `ARK_VOICE_API_KEY`），`probe.ts: voiceAuthRefFor()` 按 provider 取，工具与设置卡片共用。设置卡片的「教学视频」小节改为每 provider 一组「引用名 + 凭据行」，折叠状态下标题行也显示两个 key 的状态（配置状态是需要一眼看到的事实，不该藏在折叠里）。在隔离实例里渲染真实宿主时抓到两个只有渲染才看得见的缺陷：保存一个 key 后 `refreshCredentials` 整张替换状态（另一个 provider 变成"无法检查"），已改为合并；每 provider 一组字段塞进列方向 flex 后 `FIELD` 的 `flex-basis` 变高度、撑出 260px 空白，已让 label 回到 `ROW` 内。两条都有回归测试。细节在 `TEACH-VIDEO.md` §24。该小节**默认展开**（2026-11-23 改）：默认收起时一节里什么也看不见，正是"这条需求没落实"的观感来源；展开状态下卡片自动探测一次机器，所以列出的版本是当下的。

**一页承载多句（2026-11-24 提案，2026-11-25 实现）**：一条真实片子（`video-hypatia`，七幕 196 页）把「页号即句号」这个契约的缺口摆到了明面上。三页讲同一件事的三个次第时，页面元素框实测**完全重合**，观众仍读成翻页，因为页号是句在段内的下标（当时 `renderSegments` 里的 `findIndex`，现在由 `storyboard.ts` 的 `pageSlots` 解析），deck 只能被动接收 `teachPage(n)`，既不知道哪几句属于同一页，也不知道进页时该亮到第几拍。不改代码的极限是「固定页码 + 常驻标题 + 变化下沉到细节行」，让同一版面**看起来**像一页；要真的共享一页，得给 `storyboard.yaml` 的 sentence 加两个可选键 `page` 与 `enter`，改动集中在三处（`storyboard.ts` 的键白名单、`pipeline.ts` 的页号、`slides.ts` 切页后开录前的那一次 `teachCue`），校验侧加四条（同页跨句 fragment 递增、`page` 单调不减、`enter` 小于本句首个 cue、按页映射核对页数）。两条路明确不走：把三句合一句（86 字约 17 秒，超 8 秒预算，且合成后只剩一条 cue，页内节奏反而丢），以及在 deck 里放「页号 → 句号」映射表（句序一调整就静默错位，没有任何检查会发现）。跨句仍是硬切、重录仍只花一句的钱，这两条不因本提案改变。同时把「SVG `<g>` 上的 `class="fragment"` 也计入节拍」写成契约：现有实现已支持（`countDeckFragments` 数正则、`<g>` 落在 section 内、`teachCue` 一视同仁），文档没写，所以一页内「三张卡依次亮」现在只能靠拆页绕开。**2026-11-25 已实现**：`pageSlots` 把「句 → 页」与「进页时已亮到第几拍」从稿子算出来（只算不判），录制器在切页与 300 ms 等待之间调一次 `teachCue(enter)`，`rules.ts` 的 `pageFindings` 拒绝写坏的页映射（局部声明、页回退、`enter` 与首个 cue 撞、`enter` 让画面倒退），`auditDecks` 用同一份映射核对页数与该页的 fragment 上限；词级时间戳下这两个键不生效，只给一条 warning。落成时顺带发现并修掉四处既有缺陷：模板 deck 的 `teachPage` 用 `Reveal.slide(n, 0, 0)` 在切页时就点亮第一拍（于是每页的第一条 cue 永远不生效、`enter: 0` 无法兑现，改成 `-1`）；两处 fixture 与契约不一致（节拍元素没写 `class="fragment"`）；以及 `deckPageFragments` / `countDeckFragments` 把注释与 `<script>` 里的字面量当成真标记，让出厂模板自己的「一页 deck」被数成两页（现在只看真标记）。完整理由、编号规则的反转处、实现记录与离线验收（含真渲染抽帧断言第 2 句首帧＝第 1 句末帧）见 `TEACH-VIDEO.md` §25。
