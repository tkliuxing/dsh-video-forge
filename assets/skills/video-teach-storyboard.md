# Video Teach Storyboard — 教学视频的分镜怎么写

教学视频是**旁白驱动**：先定每一句讲什么，画面再跟着词走。手写入口只有 `storyboard.yaml`，音频、时间轴、分段、成片都由它派生。

## 和生成路线的分工

| 要什么 | 用哪条路 |
|---|---|
| 真人感的场景、镜头运动、角色 | `video_generate`（在线模型） |
| 公式推导、坐标系、逐项累积的动画 | `video_teach_render` + `engine: manim` |
| 幻灯片式讲解、要点逐条出现 | `video_teach_render` + `engine: slides` |

**只用 `slides` 是完全合法的路线**：不装 Manim / Python / TeX 也能出片，只需要 `ffmpeg` 与一个 Chromium。只有需要公式推导时才值得为 `engine: manim` 装那套工具链（见 video-teach-manim）。两条路线都落在 `renders/<shot>/`、都按 `vNNN` 递增，互不共享状态。

## 文件

```yaml
meta:
  title: 为什么 1 + 1/4 + 1/9 + … = π²/6
  voice:
    provider: deepseek                            # 默认；volcengine 是另一个选择
    speaker: stella                               # deepseek 有 stella / tide；volcengine 必须写 zh_female_…_bigtts
    speed_ratio: 1                                 # 可选，整数；deepseek 不支持调语速
  video:
    size: [1920, 1080]                            # 可选，默认 1080p
    fps: 30                                       # 可选
  cover: cover/index.html                         # 可选：封面页；缺省就没有封面（不拿成片首帧顶替）
segments:
  - id: s01
    engine: slides
    deck: slides/s01/index.html                   # 省略时取 slides/<id>/index.html
    sentences:
      - id: s01-1
        say: 先看前几项完全平方数的倒数，它们一次比一次小。
        cues:                                     # 2 个 fragment → 3 次变化，见「页内节拍」
          - { fragment: 1, at_progress: 0.27 }
          - { fragment: 2, at_progress: 0.54 }
         # volcengine 才能写 at_word: { fragment: 1, at_word: 先看 }
  - id: s02
    engine: manim
    scene: scenes/s02.py                          # manim 段必须给 scene
    sentences:
      - id: s02-1
        say: 把这些部分和画成折线，它会逼近一条水平线。
```

## 七条硬规则

1. **句子 id 全文唯一，返工单位由旁白契约定**（见下表）：逐句契约一句一个录制与重试单元（改一句只重录那一句，`sentences: [<id>]`）；母带契约一个 slides 段一个单元——改一句台词要重合成整条母带、重录整段画面。
2. **`say` 是念出来的字**，不是标注、不是提示词。中文一句 15–40 字；超过 120 字警告，超过 300 字拒绝。
3. **cue 两种写法，取决于 provider**：`at_progress`（0–1，实测时长比例，两个 provider 都认，是 `deepseek` 下唯一可用的写法，**分母含句尾停留**）；`at_word`（稿子里看得见的词，只有 `volcengine` 能写，它返回字级时间戳；`deepseek` 下写会被拒绝并提示改用 `at_progress`）。一条 cue 只能写一个；都不写表示这句一开始就切。它按语义给节拍，**不要据此承诺"讲到哪个字画面动到哪"**。
4. **`fragment` 从 1 起、页内递增**。它是 reveal 的 fragment 序号，不是自由标签：页模式按页重来（第 2 页第一拍又是 1）；纯 cue 模式全片一路递增，多页 deck 由录制器按号翻页。
5. **换页本身算第一次画面变化**：一页 n 个 fragment → n+1 次变化，第 k 个 fragment 落在说话时长的 k/(n+1)（算法见「页内节拍」）。一句放 2–3 个节拍最舒服，超过 3 个通常说明这句讲了两件事，该拆句——`video_teach_plan` 会报出来。
6. **每句以句末标点收尾**。`volcengine` 把整份稿合成一条母带（约 480 字一块、块内一次请求），`。` 只补在**块内**相邻句之间，块与块是两条音频直接拼接；上一句用逗号收尾只会换来逗号级换气，边界会糊。`deepseek` 逐句请求、不合并，标点决定它自己的停顿长短；问句用 `？`、感叹用 `！`。
7. **停顿策略随 provider**：`deepseek` **不补**（气口本就自然，补了反而像赶）；`volcengine` 只在 `merge: none` 的逐句合成时按标点补，且只补不裁——`。` 约 400 ms、`？`/`！` 约 480 ms、`，`/`、`/`；` 约 170 ms、无标点约 120 ms，母带由服务自己断句、插件不再逐句补。两者都不裁语音自身的停顿。

## 两种旁白契约

先定走哪条，再决定稿子和返工方式。`video_teach_plan` 的 `picture:` 行会同时写画面驱动与旁白契约（母带下还会点名 `audio/narration.mp3`）。

| | `deepseek`（逐句契约） | `volcengine`（母带契约） |
|---|---|---|
| 旁白 | 逐句请求、逐句文件 `audio/<id>.wav` | **一条母带** `audio/narration.mp3`，句子是 `beginMs` + `durationMs` 区间 |
| 画面驱动 | 页模式：一句一页，`at_progress` 按实测比例 | cue 模式：节拍挂在 `at_word` 的词上；每句开头翻到这一句第一个节拍所在页，句中跨页的拍再翻一次 |
| 录制 | 一句一次 `page.goto` | **一个 slides 段一次连续录制**，deck 只加载一次 |
| 句间接缝 | 硬切或 `meta.transition` 尾转场 | **没有接缝**：翻页就是转场，录在它发生的时刻 |
| 返工单位 | 一句 | 一个 slides 段（`sentences:` 自动扩到整段并报告多录的句 id） |
| `timings.json` | 每句 `audio` + 相对词时间 | 根上 `narration` + 每句 `beginMs`，两者互斥 |

**怎么选**：默认 `deepseek`（逐句请求、气口自然，跨句最像同一个人，不需要词级对轨）。需要下面三件之一才换 `volcengine`：`at_word`（说到某个词画面就动）、`speed_ratio`（整数语速）、整片一条音轨的连续语气——只有它给得出。换过去要接受两个代价：**返工单位变成段**，以及**没有页尾停留可补**。想两者兼得，用下面的 `merge: none`。

设置里配凭据，**引用名跟 provider 走**：`deepseek` 用 `DEEPSEEK_API_KEY`（Bearer），`volcengine` 用 `ARK_VOICE_API_KEY`（X-Api-Key），在「教学视频」里各一行；视频生成的 `ARK_API_KEY` 与语音无关，不能拿来当语音 key。`speed_ratio` 在 `deepseek` 下**静默忽略**（请求里没有语速字段），不报错也不生效。

**契约默认由 provider 决定，`merge` 是唯一的开关**（`auto` 默认 / `none`）：`provider: deepseek` → 恒为逐句契约；`provider: volcengine` → 默认母带，narrate 带 `merge: none` 回到逐句（逐句文件 `audio/<id>.mp3`，可只重做一句、可补页尾停留、可用 `meta.transition`，代价是跨句语气会漂）。用在隔离 A/B、逐句音频单独交付、或必须给某一屏补停留时。**换契约要重新 narrate**，改参数不会把已有母带拆开。

母带契约的三条后果，写稿前就要知道：

- **没有「页尾停留」可补**：句间停顿由母带气口决定，`video-teach-iterate` 的补静音流程只适用于逐句契约。
- **区间必须铺满母带**：span 0 从 0 起、后一段接着前一段；解析时拒绝有缝或重叠（报 `must tile the master`）。手改文件最容易踩这条。
- **`meta.transition` 不生效**（plan 会提示）：没有接缝可切，deck 自己的页切换就是转场。

## 页内节拍：按变化次数算，不要手写比例

默认 provider 没有词时间戳，节拍由作者给比例，而**给多少是算出来的**：一页有几个动作，动作就均匀落在这一句的相应位置。

- 一页 n 个 fragment → **n+1 次画面变化**：换页是第 1 次（t = 0），第 k 个 fragment 是第 k+1 次，落在"说话时长"的 k/(n+1)。
- 说话时长 = `durationMs` − 尾停留静音（没补过就是 `durationMs`）。**尾停留不是稿件的字段**，它是对音频的后期处理（见 `video-teach-iterate` 的「页尾停留」）。
- 换算成 `at_progress` 时分母是**含尾停留的** `durationMs`：

  ```
  spoken         = durationMs − holdMs
  at_progress(k) = (k/(n+1) × spoken) / durationMs
  ```

  例：n = 2、说话 4.16 s、尾停留 1 s → `durationMs` = 5.16 s，两拍在 1.39 s 与 2.77 s，`at_progress` ≈ 0.27 / 0.54。念完前动作已全部播完，剩下的 1.39 s + 1 s 静默留一屏完整画面。

**不要手写固定的 0.4 / 0.72**：那个比例和这一页有几个动作无关，加了尾停留后分母变长会把动作整体往后推，最后一拍贴住句尾，观感是"念完了才动，然后干停一秒"。**改了 deck 页数或某页 fragment 数，cues 要整页重算**（只重渲染，不用重录旁白）。做法：数每页 `.fragment` 个数、读 `timings.json` 的 `durationMs`、按公式写回稿件；deck 的 `<section>` 顺序必须与句子顺序一致，否则数与句错位。算出第一拍低于 20% 时 plan 会给 warning——通常是在提示该拆句或拆页。

## 一页承载多句：`page` / `enter`

几句讲同一件事的次第时，元素框往往完全重合，翻页感只剩页码和标题在换。让它们共用 deck 的一个 `<section>`，稿件用两个可选键说明页归属：

```yaml
sentences:
  - id: a00-6
    say: 第一个负责存。
    page: 5                       # 从 0 起的页号；缺省＝本句在段内的下标
    cues: [{ fragment: 1, at_progress: 0.3 }]
  - id: a00-7
    say: 第二个负责自己组织。
    page: 5
    enter: 1                      # 进这一页时已经亮到第 1 拍
    cues: [{ fragment: 2, at_progress: 0.3 }]
```

`enter` 不写时按「同页上一句**留在屏幕上的拍数**」推算（本句是该页第一句时为 0）。写出来与推算值相同只是省得读稿的人自己推；更大是刻意在句首跳拍（合法）；更小会被拒绝。独立成页的句子也可以写 `enter > 0`，效果是「这一页一打开就亮着几拍」，这时 `page` 写它自己的下标、其余句子可以不写。两个键都只能是非负整数，且 `enter` 必须与 `page` 写在同一句上。

**共享页内编号要跨句继续递增**（第 1 句 1、第 2 句 2、第 3 句 3）：`teachCue` 幂等，同页第二句若又从 1 编号，第一拍只是把已经亮着的再确认一次，画面不动。不同页之间照旧每页从 1 起，判定看两句的 `page` 是否相同。

以下会被拒绝（`video_teach_plan` 在花钱前报出）：

1. **只给一部分句子写 `page`**。唯一例外是「`page: <它自己的下标>` **且**写了 `enter`」（这一页一打开就亮几拍，不挪页）。其它情况（声明了别的页，或写了 `page: i` 却没写 `enter`）必须整段都写：共享关系与进页状态都要看相邻句。
2. **`page` 回退**：录制严格按句序，页号变小等于让画面倒着走。
3. **`enter` 不小于本句第一个 cue 的 `fragment`**：那一拍开录前就亮过，cue 到时不会有变化。改法是一个区间——不小于上一句留下的拍数、小于本句首个 cue；区间为空时唯一出路是按整页重编号。
4. **`enter` 比同页上一句留下的拍数还少**：写出来的 `enter` 是权威值，比承接值小意味着开录瞬间有一拍**消失**（画面倒退）。要承接就不写，要换状态就写更大的值或换页。同一句最多报一条。
5. **同一页内 fragment 没有递增**。
6. **`enter` 没写 `page`**：解析期就拒绝并给行号，只写 `enter` 说不清进哪一页。

deck 侧另有三件（页必须真实存在、`max(page) + 1` 超过页数会被拒绝；deck 多出来的页不会被录到，只给 warning；页数数不出来时明说"页号没核对过"），见 `video-teach-slides` 的「一页承载多句」。

三条容易误会的：`volcengine`（cue 模式）与 manim 段**都不看这两个键**，写了 plan 会提示；**母带契约不需要它们**（一个段连续录，节拍没走到下一页就是"还在同页"）；**共享页换不来转场**——同页没有页码可翻，硬录只会让下一句的 `enter` 状态提前闪进画面（plan 会把这条当降级说出来）。

**共享页改变了「这句没有 cue 也不算缺陷」的前提**：单独一页时换页本身就是变化；共享页上若这一句既不开新页、也不写更大的 `enter`，整句画面一动不动，plan 会记为 silent 并点名。要么给它节拍（编号接着上一句数），要么让它独享一页。**每页 6 个 fragment 的上限仍然成立**（约定，不由代码强制），三句各两拍正好到顶。

## 跨句转场：`meta.transition`

只在**逐句契约**下有效（`deepseek`，或 `volcengine` + `merge: none`）；母带契约没有接缝，写了不生效、plan 会提示删掉，`exitMs` 恒为 0、接缝类 finding 一并跳过。逐句契约里句子之间默认硬切，要让翻页发生在画面里（含跨页 Auto-Animate 形变），在 `meta` 里声明一次：

```yaml
meta:
  transition:
    mode: deck          # deck | none；none 等于不声明
    durationMs: 520     # 100–1200，必填，不给默认值
sentences:
  - id: a00-4
    say: 这句念完之后画面才会翻页。
    transition: none    # 可选：这一句尾部回硬切
```

1. **时长归稿件，形态归 deck**。稿件只写"多长"，淡入/滑动/缩放/跨页形变都在 deck（`data-transition`、`data-auto-animate`）；逐句只允许写 `transition: none`，写别的形态会被拒绝。`durationMs` 要不短于 deck 的 `window.teachPageTransition`，否则转场只录到一半就被切（warning）；跨页 Auto-Animate 还要对齐 `autoAnimateDuration`。
2. **只有"同段、同 engine、下一页 ≠ 本页"才有转场**：同页两句之间没有，段与段、幕与幕一律硬切（拿不到下一页初态）。
3. **它让每句长了一点**：时间轴里每句多出 `exitMs`，成片时长、SRT 起点、逐幕验收都按 `durationMs + exitMs` 算。**改了某句版面，它前一句的尾转场还停在旧版面**——要重录前一句（`video_teach_render sentences: ["<前一句 id>"]`），`seam_findings` 会点名但不自动重录。

转场**录在前一句尾部**，所以句首永远是完整构图、句尾的最后一屏停留也完整。plan 的 `transitions:` 一行写清多少句有转场、多出多少毫秒、哪些被降级（`same-page` / `segment-end` / `manim` / `cue-mode`）。

## 写完先做什么

```
video_teach_plan        # 校验 + 估时 + 报本机缺哪个可执行 + 说明走哪条契约（不花钱）
video_teach_narrate     # 合成旁白，写 timings.json（付费、联网）
                        #   deepseek：逐句请求；volcengine：一条母带 + 每句 beginMs
# ↓ 只对逐句契约：
#   需要页尾停留 → 补静默并改写 durationMs（见 video-teach-iterate）
#   停留定了 → 按每页变化次数重算 cues
video_teach_render      # 渲画面并拼成 renders/<shot>/vNNN.mp4，旁白烧进画面
video_teach_export      # SRT、timeline.json、deck/，以及写了 meta.cover 才有的两张封面
```

**先跑 plan 再花钱**。解析期错误给行号与具体键；内容与 deck 规则按句子 id 与键点名（不给行号）。它还会读 deck HTML，检查录制器要用的三个全局（`teachReady`、`teachCue`、`teachPage`——页模式与多页 cue 模式都要它）与页数是否够用。cues 依赖 `durationMs`，所以顺序是先定尾停留、再算 cues、最后渲染。

## 封面：单独一页 HTML，两种画幅

封面是**作者写的一页**，不是成片首帧、也不是 deck 首页：首帧通常是半句话加动画中途，缩到 300 px 读不出。

- 稿件写 `meta.cover: cover/index.html`（相对稿本目录）。不写就没有封面，`video_teach_export` 会明说，不拿首帧顶替。
- 截图**两次**：1920×1080（16:9）与 1440×1080（4:3），落到成片旁 `vNNN.cover-16x9.png` / `vNNN.cover-4x3.png`。两种画幅等高只改宽，所以版面用一个 media query 写一次，别写死 `width: 1920px`：

  ```css
  h1 { font-size: clamp(40px, 6vw, 90px) }
  @media (max-aspect-ratio: 4/3) { h1 { font-size: 72px } }  /* 4:3 下别让标题出界 */
  ```
- 契约比 deck 轻：**不需要**三个全局。截图前等 `document.fonts.ready` 加 150 ms，所以别写无限动画（会截到中间态），也别依赖需要点击才出现的内容。
- 截完会数一次颜色：整页只有一种颜色就当失败（样式没加载或脚本报错），不会悄悄出一个纯色封面。
- **一句话能读清**：一个主标题 + 至多一行副标题。片长、期号放副标题，不要第三行。

## 常见错误

- `engine: manim` 没写 `scene`，或 `engine: slides` 写了 `scene`——两者不能互换；不想装 Manim 就改成 `slides` 并删掉 `scene`。
- `at_word` 写了稿子里没有的词（画面永远不会动），或在 `deepseek` 下写 `at_word`——都会被拒绝。
- **手写固定的 `at_progress`（0.4 / 0.72）**：与这一页的动作数无关，加了尾停留会推到句尾；落在 20%–80% 之外仍会 warning。
- **用尾停留代替句内节拍**：尾停留只管最后一屏看得住，动作本身仍要在念完前播完。
- **改了 deck 的 fragment 数却没重算 cues**：节拍落空或挤在句尾。
- **共享页上忘了让编号跨句递增**，或 **`enter` 写成等于/大于本句第一个 cue 的 fragment**——都被拒绝。
- **以为共享页能拍出句间过渡**（逐句契约每句独立录制，跨句必然硬切），或**在 `volcengine` 稿子里靠 `meta.transition` 要页间转场**（母带没有接缝）。
- **以为母带契约能"只重录一句"**：`video_teach_narrate sentences: [...]` 会直接拒绝，`video_teach_render` 会扩到整段。
- **改了台词只跑 `video_teach_export`**：画面里的字幕与外部 SRT 同源于 `timings.json`，export 不动画面。正确顺序是 `narrate → render → export`。
- **把封面画成 16:9 固定宽度**：4:3 那张会被裁掉两边。
- 段落误当句子塞进一条 `say`（触发字数上限，重录代价变整段）；**一句里塞两个句号**（会被切成两句，但时间轴只认这一条的 id）；**句子之间没用句号**（合并时插件会补，但逗号级换气让边界发糊）。

## 内容与时间线的规则（`video_teach_plan` 会检查）

上一版样片踩的坑不是渲染问题，是内容与时间线打架：幻灯段有一句没写 cue，画面停了四十秒；Manim 段三句共用一个场景，同一段动画播了三次。plan 会按句子 id 报出来。

1. **一句的时长预算**：中文 15–40 字、约 3–8 秒（按每秒 5 字估，实测 876 字念了 174 秒）。低于 2 秒画面来不及看清，超过 8 秒一张画面撑太久。
2. **每句话都要带来一次画面变化**。`volcengine` 下 slides 段每句至少 1 个 cue，没有就记为 silent 并点名；`deepseek` 下没写 `page` 时"这句没有 cue"不算缺陷（换页就是变化），要看的是页内节拍（2–3 个最舒服）；**共享页是例外**，见上一节。
3. **cue 的 fragment 要落在它所在那一页实际拥有的数量之内**。纯 cue 模式按整份 deck 核对，越界是结构性错误、直接拒绝；页模式按页核对，越界给 warning 并指出第几页（模板的 `teachCue` 会在页末夹住，不翻页，节拍就落错位置）。页模式不同页之间不用递增，**同一页内跨句必须递增**；纯 cue 模式里重复且不递增可以渲染，但画面不动，是 warning。
4. **Manim 段一句一场景文件、一句一类**。多句复用一个场景就是同一段动画重复播；校验会列出所有共用该场景的句子 id——要么拆场景，要么并成一句。
5. **节奏密度**：全片平均每 4–8 秒一次画面变化，平均间隔超过 8 秒 warning；`volcengine` 下连续两句都没有变化会额外点名这一对。
6. **时长与画面互相配平**：Manim 场景自身时长落在该句旁白的 70%–100%（按这个比例配 `run_time`）。短了尾部冻结、长了被截断，渲染会兜住但观感是断的。

除 fragment 越界外这些都是 warning：规则不判断品味，只提示"这张画面会停多久"，改不改由作者定。

## 多幕并行：把稿本拆成一幕一份

片子分幕多、要同时出片时，**并行单元是一份稿本，不是一个目录，也不是一个会话**。顺序执行时一个人从头看到尾；五幕同时派出去之后，问题全藏在接缝上。

每一幕一份稿本、放自己的子目录：

```
runs/<幕>/storyboard.yaml                    只有这一幕的句子
runs/<幕>/slides/<幕>/                       deck 副本（录制器读的是它）
runs/<幕>/audio/  timings.json  .dsh-video/  这一幕的私有状态
```

调用工具时**每次都带 `storyboard`**（`video_teach_plan storyboard: runs/a05/storyboard.yaml`，`video_teach_render storyboard: … shot: a05`）。漏掉它就回去动主项目那份稿本；**给子会话传 `cwd` 帮不上忙**——工具读的是会话创建时从父会话继承的目录。

项目根取**稿本所在目录**，所以 `audio/`、`timings.json`、`.dsh-video/` 自然落在 `runs/<幕>/` 里，五幕互不覆盖；成片仍落在工作区根的 `renders/<幕>/`，回收不用搬文件。这两条路径是分开的，别去改。

派发前主线先做掉四件事：

1. **铺节拍**：每页几个 `fragment` 一次定死。压暗强度这类视觉参数只能有一个出处，五个子任务各调会分叉。
2. **同步 deck 副本**：主项目改了 `slides/<幕>/` 没拷进 run 目录，渲出来还是旧图且不报错；`drift` 能查出来。
3. **钉解释器**：`runs/<幕>/.python-version` 写 3.11.x（系统 python 常常没有 PyYAML，节拍脚本会崩在 import）。
4. **记基线**：主项目稿本与 `timings.json` 的 sha256，回收时用它证明没被碰过。

插件的 `assets/teach/runs.py` 用 `prepare --act <幕>` 把这些一次做掉，顺带把本幕稿本切进 `runs/<幕>/storyboard.yaml`（拷进项目 `script/runs.py` 再用）。

三件事**不要**委托给子任务：**事实一致性**（同一句错判断会在两幕各写一遍，审计放合并阶段对全片统一做）、**视觉参数**（只能一个出处）、**验收**（子任务只能报"渲完了"，验收要看帧、听音频，见 `video-teach-iterate` 的「逐幕返工与合并」）。完整规程（提示词最小集合、回收清单、六条禁止事项）见插件仓库的 `docs/TEACH-PARALLEL-ACTS.md`，它不在你的工作区里。

## 做宣传教学片时：结构比画面先定

给产品或插件做宣传片，前两稿被打回通常不是渲染问题，是结构问题：

1. **钩子从观众的问题开始**，不要用"这条片子是它自己做的"这类自指彩蛋开场。观众得先认出自己的痛（"同一个镜头抽十几次，分不清哪一版能用"），才愿意听你怎么解决。
2. **一句话主张要能直接念出来**，且不和后面的命名打架。同一个词既当贬义（痛点）又当路线名，观众第一分钟就觉得矛盾；主张句只讲纪律，路线名留到分岔页。
3. **两条路线要用结构体现**：抽卡路线（在线模型）与本机路线（slides + Manim）至少各一页细节，中间一页正面回答"选哪条"，再点明两条都落在同一个 `renders/`、同一套版本号。
4. **先讲价值、后讲操作，安装命令最多出现一次**；加一页就要合并一页——每多一句多一次 TTS 费用，片长 60–75 秒比较稳。
