# 视频拆解离线 HTML 方法论

## 目标

把一个视频链接变成一个可以离线打开的单页 HTML 学习包。这个学习包不只是字幕稿，而是包含完整元数据、音频校验、转写文本、自然章节、白话提炼、动态 SVG 图解、真实视频截图、整页预览图和长图切片。

最终目录建议如下：

```text
<输出目录>/<安全标题>/
  index.html
  metadata.json
  media_status.json
  transcript.json
  transcript.txt
  transcript.vtt
  chapters.json
  raw/
  media/
  frames/
  qa/
  slices/
```

## 输入

必需输入：

- 视频 URL。
- 输出目录。
- 语言，通常中文为 `zh`，英文为 `en`。
- Cookie 来源，常用 `chrome`。
- 本地 Whisper 或 `faster-whisper` 模型。
- 可兼容 OpenAI Chat Completions 的大模型接口，用来做章节分析、翻译、内容压缩和 SVG 内容规划。

推荐环境变量：

```powershell
$env:OPENAI_BASE_URL="https://your-compatible-endpoint/v1"
$env:OPENAI_API_KEY="your-key"
$env:OPENAI_MODEL="your-model"
```

## 平台适配层

平台适配层只做一件事：把不同站点的页面数据转成统一字段。

统一字段至少包括：

- `platform`：平台名，例如 `bilibili`、`douyin`。
- `id_label` 和 `bvid` 或平台视频 id。
- `title`：标题。
- `owner.name`：UP 主、作者或账号名。
- `description`：简介。
- `tags`：标签或话题。
- `cover_url`：封面地址。
- `duration`：平台元数据时长，单位秒。
- `pages`：分 P 或章节列表，能拿到就保留。
- `source_url`：原始 URL。
- `raw`：原始平台响应保存到 `raw/`。

B 站推荐顺序：

1. 先用 `yt-dlp --cookies-from-browser chrome --dump-json` 获取完整元数据。
2. 如果 Chrome cookies 解不出来，调用 B 站公开 view/playurl 接口作为 fallback。
3. 保留标题、UP、分 P、简介、标签、封面、时长、BV 号和原始接口响应。

抖音推荐顺序：

1. 从 `modal_id`、`video/`、`share/video/` 或 URL 参数里解析视频 id。
2. 访问移动分享页或可解析页面。
3. 从 `window._ROUTER_DATA` 或等价嵌入数据里取 `item_list`。
4. 保存标题/文案、作者、话题、封面、视频时长和可播放地址。
5. 下载时带移动端 UA 和 referer，避免拿到空文件或重定向异常。

## 媒体下载和时长校验

下载阶段目标是拿到：

- 最佳可用视频文件，用于截图和视觉证据。
- MP3 音频文件，用于 Whisper 转写。

基础策略：

1. B 站可以用 `yt-dlp` 或接口拿 dash 音频/视频地址，再用 `ffmpeg` 下载。
2. 抖音通常下载 play URL 得到 MP4，再抽取 MP3。
3. MP3 转码建议：

```powershell
ffmpeg -y -i input -vn -codec:a libmp3lame -q:a 2 audio.mp3
```

4. 校验时长：

```powershell
ffprobe -v quiet -print_format json -show_format audio.mp3
```

判定规则：

- `abs(ffprobe_audio_duration - metadata_duration) <= max(metadata_duration * 0.05, 5s)` 视为正常。
- 超出 5 percent：重下或标记 `duration_mismatch`。
- 如果平台没有可靠 `duration`，以视频时长或音频时长作为参考，并在状态里写清楚。

## 转写

推荐使用本地 `faster-whisper`，减少长视频成本和中断风险。

模型选择：

- 中文：`large-v3-turbo` 或本地 turbo 模型，语言参数 `zh`。
- 英文：`small.en`，后续章节和摘要翻译成中文。
- CPU 环境：`compute_type=int8`，线程数取 CPU 核心数附近。

输出文件：

- `transcript.json`：保留每个 segment 的 `start`、`end`、`text`。
- `transcript.txt`：人类可读 `[start-end] text`。
- `transcript.vtt`：可回跳和外部播放器使用。

尾段校验：

- 取最后一个 segment 的 `end`。
- 与 MP3 时长比较。
- `abs(audio_duration - last_segment_end) <= max(audio_duration * 0.05, 5s)` 视为覆盖正常。
- 如果尾段明显短，优先重新转写；如果仍异常，在 HTML 顶部标记转写尾段异常。

## 章节分析

章节不是固定模板，而是跟着视频自然结构走。常见拆法：

- 开场提出问题。
- 背景/概念澄清。
- 误区或陷阱。
- 操作步骤。
- 示例演示。
- 对比验证。
- 结论和行动建议。

每章需要产出：

- `title`：短标题。
- `start`、`end`：可回跳视频时间戳。
- `question`：这一段解决什么问题。
- `trap`：容易误解或做错的地方。
- `steps`：可执行步骤或推理路径。
- `conclusion`：白话结论。
- `key_quote`：来自原文的短关键引用。
- `visual_anchor`：视频里最能证明这一章的画面。
- `diagram_type`：SVG 类型。
- `diagram_notes`：图中要出现的关键词、关系和箭头。
- `frame_hint`：截图选择提示。

长视频建议先按 4 分钟左右切 transcript chunk，让大模型先做局部总结，再汇总成全局章节，避免一次塞入过长上下文。

## SVG 图解规则

SVG 必须来自本章真实内容，不做装饰图。判断方式很简单：如果把图从这一章移到另一章也能用，它就是不合格的。

映射规则：

- 流程/操作：画步骤、路径、节点和箭头。
- 概念解释：画关系、分层、中心概念和周边概念。
- 时间变化：画时间线、阶段和转折点。
- 对比选择：画矩阵、左右栏、取舍点。
- 风险误区：画检查表、决策树、错误路径和正确路径。
- 数据或比例：画简图、柱形、刻度或范围。
- 因果推理：画链路、因果箭头和反馈关系。

图内必须包含：

- 本章关键词。
- 真实关系。
- 箭头或连接线。
- 标签或阶段名。
- 和正文一致的结论。

图注统一用：

```html
<figcaption>图解：章节标题</figcaption>
```

## 真实截图规则

界面或操作演示类视频必须为每章补一张真实帧。包括但不限于：

- 画布。
- 控制台。
- 剪辑器。
- 文档。
- 网页后台。
- 软件操作。
- 代码或数据面板。

抽帧策略：

1. 在章节时间段内选多个候选点，例如 20 percent、50 percent、80 percent。
2. 长视频可以先分片并行抽候选，粗筛信息量。
3. 用图像清晰度、边缘数量、亮度范围、文件大小和 OCR 可读性做评分。
4. 选信息量最大且界面最清楚的一帧。
5. 用精确命令导出：

```powershell
ffmpeg -y -ss <seconds> -i video.mp4 -frames:v 1 -q:v 1 frames/<阶段名>_<秒数>s.jpg
```

文件名建议包含：

- 章节序号。
- 阶段名或主题。
- 秒数。

图注统一用：

```html
<figcaption>视频时间戳：mm:ss - 画面说明</figcaption>
```

## HTML 输出

HTML 必须离线可打开。

要求：

- 单页 `index.html`。
- CSS 内联。
- SVG 内联。
- 截图、封面、媒体状态等使用相对路径。
- 不依赖 CDN。
- 每章顺序为：正文 -> SVG 图解 -> 真实截图。
- 顶部展示元数据和校验状态。
- 每个章节标题旁带时间戳链接或可复制时间点。
- 正文使用白话短句，不堆长段落。

页面内容不应机械套固定模板。可以按内容组织为：

- 问题驱动。
- 步骤驱动。
- 案例驱动。
- 对比驱动。
- 风险清单驱动。
- 结论驱动。

## QA 渲染

HTML 生成后必须用 Chrome headless 或 Playwright 检查。

检查项：

- 页面能打开。
- 所有图片加载成功。
- SVG 数量与章节数量一致。
- SVG 不为空，宽高正常，文本数量正常。
- 截图不为空、不破图。
- 标题、正文、图注不重叠。
- 没有大面积空白或遮挡。
- 移动和桌面宽度下正文不溢出。

推荐输出：

- `qa/fullpage.png`：整页截图。
- `qa/qa_report.json`：图片、SVG、重叠和异常状态。
- `slices/*.png`：长图切片。

长图切片规则：

```powershell
ffmpeg -y -i qa/fullpage.png -vf "crop=<width>:<height>:0:<y>" slices/slice_001.png
```

- 每片高度可用 1800 px 左右。
- 相邻切片保留约 100 px 重叠。
- 尽量避免切断标题；如果自动切到标题附近，就把切点上移或下移。

## 异常处理

常见异常和处理：

- Cookie 失败：换浏览器来源，或进入平台 fallback API。
- 下载得到 403：补 referer、UA、range 头，或改移动端地址。
- 时长差异超过 5 percent：重下音视频；仍异常则标记，不继续伪装正常。
- Whisper 尾段缺失：重跑转写；如果模型持续截断，缩短输入或换模型。
- LLM JSON 破损：抽取 JSON 块，失败则重试；仍失败用启发式章节兜底。
- SVG 太泛：回到章节关键词和关系重新生成。
- 截图不清楚：扩大候选点，避开转场、黑屏、模糊和字幕遮挡。
- HTML QA 失败：修 CSS 或资源路径后重新截图。

## 已验证经验

在本机跑通过的 B 站流程：

- 输出目录：`C:\Users\17551\Documents\视频拆解输出`。
- 先尝试 Chrome cookies。
- cookies 未完全解出时，B 站 API fallback 仍可保留标题、UP、分 P、简介、标签、封面和时长。
- 本地 `faster-whisper` 可完成中文转写。
- Chrome/Playwright QA 能检查 SVG、图片、重叠和全页截图。
- `ffmpeg crop` 可把整页 PNG 切成带重叠长图。

抖音适配现状：

- 能从 `jingxuan?modal_id=...` 提取视频 id。
- 能解析分享页内嵌数据。
- 能下载 MP4、抽取 MP3、用 `ffprobe` 校验时长。
- 本次应用户要求暂停在 Whisper 转写阶段，后续可从已有媒体继续。

## 交付清单

一次合格交付应包含：

- `index.html`。
- `metadata.json`。
- `media_status.json`。
- `transcript.*`。
- `chapters.json`。
- `frames/` 中每章真实帧。
- `qa/fullpage.png`。
- `qa/qa_report.json`。
- `slices/` 长图切片。
- 明确说明是否存在 `duration_mismatch` 或 transcript tail 异常。
