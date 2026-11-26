# Video Teach Slides — reveal.js 那一段怎么写

`engine: slides` 的句子由 reveal.js 画面配旁白。播放与录屏归插件，你只需要写一个能跑的 deck 和它的 fragment。

## 最小骨架

录制器只认三个全局，**按需要**都是必需项：`teachReady` 永远要；`teachCue` 只要有节拍、或这一页有 `enter > 0` 就要；`teachPage` 页模式与多页的 cue 模式都要。缺了在**录音之前**就被 plan 拒绝。

```html
<script>
  // 页模式：切到第 n 页，并且这一页一个拍都不亮。模板用 Reveal.slide(n, 0, -1)；
  // 传 0 会在切页时点亮第一拍，于是稿件的第一条 cue 永远不生效，enter: 0 也兑现不了。
  window.teachPage = function teachPage(n) { /* 显示第 n 页，节拍全暗 */ }
  // 页内节拍：显示到第 n 步（从 1 起，对应 cues 里的 fragment），并在本页末夹住
  window.teachCue = function teachCue(n) { /* 显示到第 n 步 */ }
  // 版式就绪后置 true，录屏等这一帧（放在 Reveal.initialize(...).then 里，不要放 DOMContentLoaded）
  window.teachReady = true
</script>
```

两种驱动模式：

- **页模式（默认，`deepseek`）**：一句一页（稿件写了 `page` 时几句共用一页），句子开始切到该页，页内按 `at_progress` 依次显现。录制器先 `teachPage(该句的页)`，再按时长比例 `teachCue(fragment)`，共享页开录前多调一次 `teachCue(enter)`。节拍比例由「一页 n 个 fragment → n+1 次变化」算出（见 `video-teach-storyboard` 的「页内节拍」）。
- **cue 模式（`volcengine`）**：按词触发（`at_word`），一页或多页都行。**cue 模式 ≠ 母带契约**——前者由词时间戳决定，后者决定是否"一个段一次连续录制"（`merge: auto` 是，`merge: none` 回到逐句加载）。节拍编号在段内一路递增，录制器按这个号翻页；翻页动画从那一拍开始播，**别把跨页拍放在句尾**。一个 slides 段只有一次页面加载：上一句留下的状态就是下一句的开场，每句开录前录制器会先把页面翻到这一句第一拍所在页——所以别把"上手状态"交给 deck 自己记，也不要用 `localStorage` 之类跨加载的手段。

页模式下默认"一个 `<section>` 对应一句"，顺序必须与稿件一致，**页数不能少于该段句数**（少了后面几句停在最后一页，plan 会点名）；写了 `page` 时几句共用一个 `<section>`，页数以稿件为准。

**fragment 编号按页算**（reveal 的 fragment 是页内概念）：第 1 页 1、2、3，第 2 页又从 1 起。纯 cue 模式不分页重来，全片一路递增，多页 deck 由录制器负责翻。

页号有**两套计数**：plan 按 HTML 切 `<section>`，录制器数 `.slides > section`。纵向栈（`<section>` 套 `<section>`）让两者对不上，plan 会警告；**多页的 cue 模式 deck 不要用纵向栈**。

reveal 版的实现（`Reveal` 是单例，用 `Reveal.initialize` 而不是 `new Reveal`；它没有"跳到第 n 个 fragment"的 API，循环是幂等做法）：

```js
Reveal.initialize({ embedded: true, transition: 'fade', controls: false, progress: false })
  .then(() => { window.teachReady = true })
window.teachPage = function teachPage(n) { Reveal.slide(n, 0, -1) }   // -1 = 切页时一个拍都不亮
window.teachCue = function teachCue(n) {
  const available = Reveal.getCurrentSlide().querySelectorAll('.fragment').length
  const target = Math.min(n, available)          // 页末夹住：一个 cue 永远不会翻页
  while ((Reveal.getIndices().f ?? -1) + 1 < target) Reveal.nextFragment()
}
```

包里带了一份现成的 reveal.js（6.0.2，MIT）与模板：`video_teach_export` 把 deck 写成 `deck/<段 id>/index.html`，并把 HTML 里 `./名字` 引用的同目录文件（`reveal.js` / `reveal.css` / `theme.css`）一并拷过去，直接双击就能演示。

### 动效时长也可以声明：`teachPageTransition` 与 `teachTransition`

两个**可选**全局，各写一个毫秒数——它们说的是"我的动画有多长"，只有 deck 知道。不写，契约照样成立，行为与没有它们时一样。

```js
window.teachPageTransition = 500   // 切页动画播完要多久
window.teachTransition = 480       // 页内一拍动画播完要多久
```

- **`teachPageTransition`**：录制器在 `teachPage(n)` 之后等这么久才开始录，缺省 300 ms。**用 reveal 的 `fade` 就要写 500**——reveal.css 里它固定 0.5 s，`transitionSpeed` 改不了，按 300 ms 等会从转场中间开录（只看到每句开头有一帧在动）。其它转场听 `transitionSpeed`：`fast` 0.4 s、`default` 0.8 s、`slow` 1.2 s，要声明的是那一档的数（`slow` 写 900 不够）。写长了只是每句多等一会儿，不多录、不错位，因为 t=0 取的是等待之后的第一帧。
- **`teachTransition`**：不决定节拍时刻（录屏按拍触发，动画由 CSS 自己播），两处读它：录制器录完用它决定等多久再截末帧自检；plan 用它校验余量——某拍之后到下一拍（或到句末）的余量比它短时 warning，说清是"会和下一拍重叠"还是"句尾会被切"。不写就不校验。**声明得比实际动效短**，末帧自检会在动画中途取样，报"末帧没播完"。模板是 `--teach-dur` 的 480 ms；页里用了 `count` 或 `draw`（900 ms）就把这行写成 900。

## 排版与样式

- **一页一个主题，不超过 6 个 fragment**（排版约定，不由代码强制）。fragment 太多，旁白和画面会互相追；正文超过 10 行就该换页。
- 字号按 1080p 观看距离定：标题 44–48px，正文 32–40px，注释不小于 24px。默认 16:9，`reveal` 会把内容缩放填满，字号写小等于看不清。
- **底部留给烧入字幕**：1080p 下正文要停在**行 900 以上**，最下面 180 px（画面高的 1/6，按画面高度等比）是字幕带。拼装时这一句的旁白被烧进那条带——单行字形占行 969–1032，45 字折两行占 911–1023。`reveal` 是垂直居中的，内容一多就会压下来，压到的正是被字幕盖住的位置；所以行数多了就减行或换页，别指望版面自己躲开。`burn_subtitles: false`（或本机 ffmpeg 没有 libass）时不烧字幕，也就没有这条限制。**约定，不由代码强制**：从 HTML 看不出元素最终落在哪一行，plan 不判。
- 字体栈带中文：`"PingFang SC", "Noto Sans SC", system-ui`，不指定会在录制时回落到衬线字体。
- **公式优先用 HTML/CSS**。插件不带 MathJax/KaTeX；要就自己 vendored 一份脚本进 deck，**不能引 CDN**。也不要把 LaTeX 塞进 reveal 的 Markdown 插件再由插件 shell 调用——录屏进程不该有执行外部命令的路径。录屏时页面上**不能有外部网络依赖**（CDN 字体、图片都会抖）。
- **只改时长，不要覆盖 `transition`**。模板给了 `--teach-dur: 480ms`，而 reveal.css 给 `.reveal .fragment` 的默认过渡是 `all .2s`。要改节奏就在 section 上覆盖变量：

  ```css
  .reveal .fragment { transition: opacity 180ms ease; }   /* 别写：与 reveal.css 同特异性、后加载，会胜出 */
  ```
  ```html
  <section style="--teach-dur: 260ms">…</section>
  ```

  写上面那行的后果：`transition` 只剩 opacity，`fade-up` 的位移、`grow` 的缩放全变成瞬间跳变，而且没有任何报错——作者明明用了变体，看到的是"闪一下"。plan 会 warn 这种整体覆盖（`transition-duration` 与 `.fragment.dim` 这类变体规则不算覆盖，模板自己就这么写）。480 ms 是实测选的：400 ms 在录屏里约 32 帧、200 ms 约 16 帧，低于 300 ms 观感仍是"闪一下"；想做负对照就把某页 `--teach-dur` 设成 `0ms`，画面只剩一次跳变。

## 动效：先定画面语言，再选类

一页只用一种画面语言。先选语言，再从表里挑类：

| 语言 | 句首那一帧长什么样 | 用什么 |
|---|---|---|
| **整页先在**（讲解默认） | 版面完整、要讲的要素压暗可见 | `dim` |
| **逐条出现** | 版面是空的，一条一条加上来 | `fade-up` / `zoom-in` / 默认 `fade` |

同一页混用两种语言，观众分不清"先讲这块后讲那块"是节奏还是失误（plan 按页 warn；不同页各用一种是可以的）。

**reveal 内置类，不用写 CSS**：出现型 `fade-up` / `fade-down` / `fade-left` / `fade-right` / `zoom-in` / `fade-in-then-out`；强调型 `grow` / `shrink` / `strike` / `highlight-blue|red|green` / `semi-fade-out`。**强调型不能当出现型用**：`grow`、`shrink` 从一开始就可见（reveal 让它们 `opacity:1`），语义是"已经在场上，说到时变一下"。

**模板额外给四个**（写在随包模板 deck 的 `<style>` 里，所以**从 `assets/teach/deck/index.html` 起的 deck 自动就有**；老项目的 deck 是当初那份拷贝，需要时从模板抄一段）：

| 类 | 观感 | 用在哪 |
|---|---|---|
| `dim` | 压暗到 0.42，说到时点亮 | 整页构图、多块对照、要先看全局 |
| `draw` | SVG 路径描边画一次 | 曲线、流程线、坐标轴；`--teach-len` 不小于路径实际长度 |
| `count` | 数字从 0 滚到目标值 | 指标、金额、占比；目标写 `style="--teach-to: 95"` |
| `bar` | 条形从左边生长 | 对比量级，比并排两个数字更快看出多少 |

`count` 的数字由 CSS counter 打印，元素要留空（`<div class="fragment count" style="--teach-to: 95"></div>`）；加 `custom` 就变"先亮着 0、说到时滚"。

### 同一元素连续变形：`data-teach-stage`

跨页 auto-animate 在逐句契约里拍不到（每句开录前才切页）——除非声明了 `meta.transition`，那时它就是被录进前一句尾部的那段页切换；母带契约里它自然发生在句首翻页处。页内要连续变形：容器加 `data-teach-stage`，`teachCue` 会把 `data-step` 跟着拍数写进去，形状交给 CSS：

```html
<div class="r-stack" data-teach-stage data-step="1"><div class="mover"></div></div>
```
```css
.mover { width: 120px; height: 120px; border-radius: 10px; transition: all 600ms cubic-bezier(.2,.7,.3,1) }
[data-teach-stage][data-step="2"] .mover { width: 260px; height: 150px; background: #22d3ee }
[data-teach-stage][data-step="3"] .mover { width: 210px; height: 210px; border-radius: 50%; background: #e879f9 }
```

- **步号从 1 起，1 表示"第一拍之前"**：`data-step="1"` 是 markup 里的初态，第一拍推到 2。所以一个容器能表达"首拍前 + 每拍各一个"的状态，比这一页的拍数多一个。
- **容器本身不要当 fragment**：它靠同页其他 fragment 数拍（页上 2 个 fragment，容器走 1 → 2 → 3）；一个容器一个 `data-step`，要两处独立变形就开两个容器。
- **只在当前页有效**：独立成页时跨句不接续（每句都是一次新加载）；**共享页是例外**，`enter` 会把 `data-step` 回放到上一句留下的拍号，于是可以跨句连续变形，步号一直数到 4、5、6——按整页编号写 CSS，或让进页那几拍由 `enter` 先打到位。

### 依次聚焦

`class="fragment custom"` 不被 reveal 隐藏、也不被压暗，reveal 只负责数它推进它。做"当前项高亮、其余压暗"只要两条规则：

```css
.beat { color: #9ca3af; transition: color 400ms ease, transform 400ms ease }
.beat.current-fragment { color: #ffd479; transform: translateX(14px) }
```

比 `highlight-*` 可控：颜色、位移、字重能同时改。模板里这套类就叫 `.beat`。

### 禁用清单

- **无限循环的"信息型"动画**（转到某个角度正好说到某句）：循环相位从页面加载就开始算，到开录之间还隔着截图自检等不确定耗时，对不上。纯装饰的循环允许，但只要有重绘，帧数就涨到约 90 fps（6 秒的句子从约 25 帧涨到约 560 帧），别全片铺开。
- **为了循环动画去改 `width` / `top` / `left`**：走 layout，帧率与帧大小都更差；循环只用 `transform` / `opacity`。
- **照抄 reveal 官方 demo 的 `cubic-bezier(0.77,0,0.175,1)`**：实测前 77% 时间几乎不动（600 ms 变形前 460 ms 只走 5 px），看起来是"卡住然后突然变"。用 `ease-out` 或 `cubic-bezier(.2,.7,.3,1)`。

## 与时间轴的关系

- **有词时间戳（`volcengine`）**：`teachCue` 按词触发，稿子里 `at_word` 写哪个词，画面就在那个词发音时切换。页面在**句首**就翻过去（录制器先翻到这一句的页与拍），所以"这一句的页"在第一个字就出现，翻页动画录在句首。
- **没有词时间戳（`deepseek`，默认）**：按 `at_progress` × 实测时长触发，比例由「n+1 次变化」算出（算法在 `video-teach-storyboard`「页内节拍」）。它与发音不是逐字对齐，**不要**据此承诺"讲到哪个字画面动到哪"。
- **所有动作要在这一句念完之前播完**，不要靠句尾去补。画面长度 = `timings.json` 里该句的 `durationMs`（声明了 `meta.transition` 的那句再多 `exitMs`）。要最后一屏停住约 1 秒，得给音频尾部补静默再重算 cues（仅逐句契约，见 `video-teach-iterate` 的「页尾停留」；母带契约没有逐句音频可补）。
- **每句结尾必须是完整构图**，不留半截动画或空位；最后一屏要能独立看 1 秒以上。
- **重录单位**：改稿后 `sentences: [<id>]` 只影响这一句（逐句契约；补过页尾停留的项目要全量重录）。**母带契约下会扩到整段**——一句的代价是一段。

## 节拍够不够

`volcengine` 下按 cue 推进，**一句没有 cue 就等于这句期间画面完全不动**（上一版样片四十秒静帧就是这么来的：十六行正文塞一页，后七句没 cue，`teachCue` 下标还算错）。`deepseek` 下每句自动换页，句子之间一定有变化，要注意的变成页内节拍。五条：

1. **一句至少一个 fragment**。讲三个要点就拆三个 fragment。页模式下这句独占一页时，换页本身就是那次变化，写不写节拍都行。
2. **每页 fragment 数 ≥ 稿件在这一页用到的最大编号**。cue 模式按整份 deck 核对，越界**直接拒绝**；页模式按页核对，越界 warning 并指出第几页（模板的 `teachCue` 会在页末夹住，不翻页，节拍就落错位置）。只有真标记算数：注释与 `<script>` 里的 `class="fragment"` 不算；整份 deck 数不出来（节拍在 JS 里生成）时，cue 模式下 plan 会明说，页模式只在稿件声明过页号时才提。
3. **同一页别塞超过 6 个 fragment**，reveal 会缩放适配，行数一多字号就压到看不清。
4. **`teachCue(n)` 是"显示到第 n 步"**，`Reveal.getIndices().f` 是零基下标，两者差一；模板已处理，自己写 deck 时别把 `f` 直接当目标值。
5. **改了这一页的 fragment 数就重算 cues**（见 storyboard「页内节拍」），重算后只需重渲染，不用重录旁白。

## 静态资源：图标内联、位图外链

判据是**要不要被节拍点亮、要不要用 CSS 改色**：

| 内容 | 源文件放哪 | deck 里怎么写 |
|---|---|---|
| 图标、装饰矢量 | `materials/icons/<名字>.svg` | 构建时读文件、内联成 `<svg>` |
| 照片、插画、位图 | `materials/images/…` | `<img src="../../materials/images/…">` |

- 图标写成 `<img src="…svg">` 是错的：`<img class="fragment">` 会被计数也能整块点亮，但改不了色、没法只点亮图里的一部分（`<g class="fragment">`）。要这些能力就内联，源文件留在 `materials/icons/` 便于替换与登记。
- 位图不要内联成 base64：deck 会涨到几十 MB，录屏与导出都受拖累。
- **路径只有一种形状**：往上两层再加 `materials/`。绝对路径、`~`、`http(s)`、`../../../` 都算错——不只是 deck 用 `file://` 加载：并行派发时 `materials/` 会被拷进 `runs/<幕>/`，只有这个形状在两处都解析得对。
- 引用前确认文件存在，再用 `python3` 跑项目自己的校验器（`script/check-materials.py`）：引用缺失、路径形状不对、图标用 `<img>`、台账缺行一次报出来。项目还没有 `materials/` 时按 `video-project` 的建项目第 2 步建，教学项目走同一套目录。

## 一页承载多句（稿件里写了 `page`）

稿件侧见 `video-teach-storyboard` 的「一页承载多句」；deck 侧只要做对三件：

1. **`teachPage(n)` 幂等，且切过去时一个拍都不亮**。共用一页的几句都调同一个 `n`，而每句都是一次新的 `page.goto`，所以 deck 每次从第 0 页起来再被切到 `n`。切换动画重放无所谓（发生在开录之前），但"开页就亮着第一拍"是错的：稿件第一条 cue 会永远不生效。reveal 的写法是 `Reveal.slide(n, 0, -1)`。
2. **进页状态由录制器打，deck 不要自己记**。每句开录前顺序是 `teachPage(n)` → `teachCue(enter)` → 等 `teachPageTransition` → 开录，所以第 2 句的 t=0 已经是上一句结尾那一屏。别用 `localStorage`、`history.state` 或全局变量"接着上一句"；`page.goto` 之后这些本来也不该被信任。
3. **编号跨句递增**。共享页内 fragment 从第 1 句一路数到第 3 句，`teachCue(k)` 只要"点亮前 k 个"就自然对；若稿件让第二句从 1 重新编号，`teachCue(1)` 只是把亮着的再确认一次，画面不动——问题在稿件编号，不在 deck 的计数方式。

另外三件：**共享页要求 deck 定义 `teachCue`，即使整段一条 cue 都没有**（录制器要用它把 `enter` 打回去，plan 花钱前就查）；**上限更快撞到**——一页两句、每句两拍是常态，三句各两拍正好到顶；**页数与节拍数的边界**由 plan 分别处理：稿件声明的页号超过 deck 页数会被**拒绝**（那一页不存在），`enter` 超过该页 fragment 数只是 warning（页面一开就全亮），页数数不出来时 warning 说清没核对过。`page` / `enter` 只对页模式的 slides 段有意义，manim 段与 cue 模式静默失效。

## 跨句转场：形态归 deck

稿件侧见 `video-teach-storyboard` 的「跨句转场」。deck 侧只需让"翻页"本身值得看，两条路都不改录制契约：

- **页切换自带动画**：reveal 的 `transition`（`fade` / `slide` / `zoom` / `convex` …），或自己写 CSS。转场长度就是 `teachPageTransition` 声明的那个数。
- **跨页 Auto-Animate**：相邻两个 `<section>` 都写 `data-auto-animate`、元素用 `data-id` 对上。**真正时长是 `autoAnimateDuration`（默认 1 秒）**，所以 `Reveal.configure({ autoAnimateDuration: 0.52 })`，并让稿件的 `meta.transition.durationMs` 不小于它——补间比 `exitMs` 长会在中间被切。

**母带契约不经过这套**：一个段连续录制、没有接缝，翻页直接录在它发生的时刻；`meta.transition` 不生效（plan 会提示），要调的是 deck 的 `transition` / `transitionSpeed` 与 Auto-Animate 参数。

三条边界：**段尾还会再调一次 `teachPage(n)`**（录完正文、开录下一句之前），所以它必须能在活页面上工作、幂等，并带完整切页动画（别为了"稳"关掉动画，那正是要录的东西）；**转场落点那一页在 `enter` 状态下要看得见东西**（顺序是 `teachPage(next)` → `teachCue(enterNext)`，`enter` 常为 0，标题与坐标轴若也在 fragment 里，接缝淡出的就是一张空页；常驻元素放 fragment 外面——这条是约定，代码不判）；**共享页之间没有转场**，稿件侧不会分配 `exitMs`，`teachCue` 在段尾也不会被调。

代码会替你查（plan）：`durationMs` 短于 `teachPageTransition`（转场被截断）、deck 里裸选择器的 `.reveal .fragment { transition: … }` 整体覆盖、某一页混用 `dim` 与默认 `fade`（点明页号）；cue 模式还查多页 deck 有没有 `teachPage`、有没有永远走不到的页、页数数不出来的情形。

## 开录前最后看一眼

- `teachReady` 在 `initialize()` 的 `then` 里置 true；首屏（还没调 `teachCue` 时）就是能直接开录的版面，不是空白页。
- 页模式切到一页时一个拍都不亮（`Reveal.slide(n, 0, -1)`）。
- 该有的全局都在：`teachReady` 永远，`teachCue` 有节拍或 `enter > 0` 时，`teachPage` 页模式与多页 cue 模式。
- 内容没有压到底部字幕带：烧字幕时（默认）1080p 下最下面一行文字停在行 900 以上。
- 每页 fragment 数不少于稿件在这一页用到的最大编号；`data-teach-stage` 的容器自己不是 fragment，但同页要有足够多的 fragment 给它数拍，`data-step` 初值写 `"1"`。
- 声明了 `teachPageTransition`（reveal `fade` 就是 500）与 `teachTransition`（等于这页最长的动效）；deck 里没有整体覆盖 `transition` 的规则。
- 稿件写了 `meta.transition` 时：切页动画是真的有、`autoAnimateDuration` 与 `durationMs` 对齐、转场落点那页的 `enter` 状态不是空页。

## SVG 里的元素也能当节拍

`class="fragment"` 不限于 `<div>`：写在 SVG 的 `<g>` 上同样有效。`countDeckFragments` 数的是这个类名，`pageFragments` 按 `<section>` 切分，`<g>` 落在 section 内就算该页节拍，`teachCue(k)` 对 `<g>` 与 `<div>` 一视同仁（SVG 的 `opacity` 也吃 CSS 类）。所以"一页内三张卡依次亮"不必拆三页：一张 `<svg>` 里给三个 `<g>` 各加 `class="fragment"` 就是三个节拍。

**顺序不要依赖 DOM**：模板的 `teachCue(k)` 按页内 DOM 顺序推拍，图元排在文字前面时点亮顺序会跟稿子对不上。要指定顺序就给每个节拍元素加 `data-beat="k"`，并让 `teachCue(k)` 点亮 `data-beat ≤ k`（这需要自己写 `teachCue`，模板不认这个属性）。
