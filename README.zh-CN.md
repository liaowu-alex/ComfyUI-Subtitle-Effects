# ComfyUI 字幕动效

[![English](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-Subtitle-Effects@d850bb1197a4221f02664d242b68a60eb6e41d66/lang-en.svg)](README.md#comfyui-subtitle-effects "Switch to English") [![简体中文](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-Subtitle-Effects@d850bb1197a4221f02664d242b68a60eb6e41d66/lang-zh-active.svg)](#comfyui-字幕动效 "简体中文") &nbsp; ![ComfyUI 视频 · 字幕 4 种动效 · 许可 MIT](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-Subtitle-Effects@d850bb1197a4221f02664d242b68a60eb6e41d66/badges.zh-CN.svg)

用同一句「一颗流星轻轻落进你的梦里」，比较逐字弹出、播客滚动、光速拉伸和四行翻转。四种动效共用一条时间轴，切换时不用重新输入字幕。

[安装](#安装) · [Discord 交流群](https://discord.gg/p4U8vnY5ET) · [反馈问题](https://github.com/liaowu-alex/ComfyUI-Subtitle-Effects/issues)

![在同一段星空视频上对比四种字幕动效，每秒出现两个字。](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-Subtitle-Effects@d850bb1197a4221f02664d242b68a60eb6e41d66/demo.zh-CN.gif)

[演示视频 · 6 秒 MP4](https://github.com/liaowu-alex/ComfyUI-Subtitle-Effects/blob/d850bb1197a4221f02664d242b68a60eb6e41d66/demo.zh-CN.mp4) · [视频和工作流 ZIP](https://github.com/liaowu-alex/ComfyUI-Subtitle-Effects/archive/d850bb1197a4221f02664d242b68a60eb6e41d66.zip) · [四种效果的参数](https://github.com/liaowu-alex/ComfyUI-Subtitle-Effects/blob/d850bb1197a4221f02664d242b68a60eb6e41d66/settings.zh-CN.json)

## 工作流

![拆分后的星空视频帧与字幕输入源一起接入逐字弹出节点，再以每秒 24 帧合成视频。](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-Subtitle-Effects@d850bb1197a4221f02664d242b68a60eb6e41d66/workflow.zh-CN.jpg)

[逐字弹出工作流 JSON](https://github.com/liaowu-alex/ComfyUI-Subtitle-Effects/blob/d850bb1197a4221f02664d242b68a60eb6e41d66/spring-pop.zh-CN.json) · [星空底片 MP4](https://github.com/liaowu-alex/ComfyUI-Subtitle-Effects/blob/2e586408bda6ca76cc00018146ccae76fcb25367/stars.mp4)

这条工作流复现左上角效果。将 `stars.mp4` 放入 `ComfyUI/input/`，导入 JSON 并选中视频。字幕源、动效和合成节点都用 **24 fps**。切换动效时可以沿用同一份字幕数据。

## ✨ 特点

- **6 个节点，含 2 个字幕处理节点和 4 个动效节点**，覆盖弹跳、滚动、拉伸、翻转等剪映常见动效
- **CPU 绘制**　用 Pillow 合成文字。其他 ComfyUI 节点可能仍会使用显存
- **统一字幕管道**：自定义 `SUBTITLE_DATA` 类型在节点间传递结构化字幕，一次输入多处复用
- **5 种字幕格式自动识别**：SRT / 括号时间轴 / JSON / CSV / 纯文本
- **内置 7 款中英文字体**，也可放入自己的字体
- **逐帧渲染**，支持长字幕自动换行。长视频建议拆分为短片段

---

## 📦 节点一览

| 显示名 | 类名 | 分类 | 作用 |
|--------|------|------|------|
| Subtitle Source (字幕输入源) | `SubtitleSource` | Input | 解析字幕文本/文件为 `SUBTITLE_DATA` |
| Subtitle Text Replace (文本替换) | `SubtitleTextReplace` | Process | 在管道中批量替换/改写字幕文本 |
| Per-Character Spring Pop (逐字Q弹) | `SubtitleSpringPop` | Dynamic | 逐字 spring 弹出，渐变填色 + 描边 + 阴影 |
| Audio Cascade Scroller (播客滚动) | `SubtitleCascadeScroller` | Dynamic | 播客式多行滚动，▶ 指示当前行 |
| Speed Light Stretch (光速拉伸) | `SubtitleSpeedStretch` | Dynamic | 光速拉伸入场 + 运动模糊 + 辉光 |
| Four-Line Flip Subtitle (四行翻转字幕) | `SubtitleFourLineFlip` | Dynamic | 四行堆叠累积 + 满组整体翻转 + 强调词高亮 |

所有动效节点都接 `IMAGE`（你的视频帧）+ 字幕来源，输出叠加好字幕的 `IMAGE` 帧序列。

---

## 安装

### 方式一　手动安装

先激活 ComfyUI 的 Python 环境，再从 ComfyUI 文件夹的上一级执行以下命令。

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/liaowu-alex/ComfyUI-Subtitle-Effects.git
cd ComfyUI-Subtitle-Effects
python -m pip install "Pillow>=10" "jieba>=0.42" "hanlp>=2.1"
```

### 方式二　ComfyUI Manager

在 Manager 中搜索仓库地址 `liaowu-alex/ComfyUI-Subtitle-Effects` 安装。

安装后**重启 ComfyUI**，在节点菜单 `Subtitle Effects` 分类下即可找到全部节点。

> 依赖说明：`jieba` 用于中文分词，`hanlp` 用于「播客滚动」节点的长句依存切分（可选，缺失时自动降级到 jieba 启发式）。

---

## 🚀 快速上手

用上面六秒的星空视频练习接线。

```
[拆分视频] ────── IMAGE ──────┐
                              ├─→ [逐字弹出] ── IMAGE ─→ [合成视频] ─→ [保存视频]
[字幕输入源] ─ SUBTITLE_DATA ─┘
```

1. 原生 **Load Video** 先接 **Get Video Components**，从后者取出 `IMAGE`。使用 VHS 时也可以直接取出图像批次。
2. 放一个 **Subtitle Source**，填入字幕（见下方格式），输出 `SUBTITLE_DATA`
3. 把 `IMAGE` 和 `SUBTITLE_DATA` 一起接进任一动效节点
4. 动效节点输出叠好字幕的帧，接到保存/视频合成节点

在 **字幕输入源（Subtitle Source）** 的 `text` 中粘贴以下时间轴。保持 `format=auto`，输入源、动效和视频输出都设为 **24 fps**。

```text
(0.0, 1.0) 一颗
(1.0, 2.0) 流星
(2.0, 3.0) 轻轻
(3.0, 4.0) 落进
(4.0, 5.0) 你的
(5.0, 6.0) 梦里
```

动效节点先用包含有效条目的 `subtitle_data`，再尝试 `srt_path` 指向的文件，最后使用节点的 `text`。四行翻转的 `text` 按普通段落处理。需要精确时间轴时请连接 **Subtitle Source**。

**Subtitle Source** 优先读取实际存在的 `srt_path` 文件。此时 `auto` 按 SRT 解析，其他文件请指定格式。粘贴文字时请留空文件路径。

---

## 📝 字幕格式（自动检测）

| 格式 | 示例 |
|------|------|
| 括号时间轴 | `(0.0, 1.5) 第一句字幕` |
| SRT | 标准 `1\n00:00:00,000 --> 00:00:01,500\n第一句` |
| JSON | `[{"start": 0.0, "end": 1.5, "text": "第一句"}]` |
| CSV | `start,end,text` 三列 |
| 纯文本 | 默认每行 3 秒；设置正数 `total_duration` 后按各行字数分配时长 |

在四行翻转节点自身的 `text` 中用 `*这样*` 或 `[这样]` 标注强调词。使用带时间的字幕时请设置 `highlight_words`。

---

## 🎛️ 节点参数详解

### Per-Character Spring Pop（逐字Q弹）
逐字 spring 缩放弹出，适合海报标题/高光金句。
- `font_size` `stagger_delay`（逐字延迟）`scale_overshoot`（回弹幅度）`rotation_start`
- `fill_color_top` / `fill_color_bottom`（上下渐变）、`stroke_width`/`stroke_color`（描边，默认 4）
- `shadow_offset_x/y` `shadow_color`

### Audio Cascade Scroller（播客滚动）
多行字幕滚动，当前行最大并由 ▶ 指示，4 轴（位置/缩放/透明度/三角）同步过渡。
- `transition_duration`（过渡时长）`line_spacing` `max_visible_lines`
- `text_align`（center/left/right）、`active_color`/`inactive_color`/`inactive_alpha`
- `max_chars_per_line`（>0 时启用长句切分，自动断成多条短字幕）

### Speed Light Stretch（光速拉伸）
横向拉伸 + 运动模糊的「光速入场」，配青色辉光。
- `scale_x_start`/`scale_y_start` `motion_blur` `duration`
- `easing_curve`：`linear` / `ease_out_cubic` / `ease_out_quint` / `ease_in_out_cubic` / `spring`
- `glow_radius`/`glow_strength`/`glow_color`、阴影参数（含 `shadow_blur`）

### Four-Line Flip Subtitle（四行翻转字幕）⭐
本插件的核心动效：字幕按组（默认 4 行）累积堆叠，新行入场、旧行上移并缩小；每满一组，整层旧字幕**整体翻转**（方向交替），新组从翻转后的字幕后方进入。
- 颜色：`text_color` `highlight_color` `stroke_color` `shadow_color`
- 强调：`highlight_mode`（auto/manual/off）`highlight_words` `max_red_per_group`
- 字号：`font_layout_mode`（`fit_active` 激活行撑满安全区 / `fixed`）、`base_font_1~4`（四级字号梯度）、`scale_font_to_width`
- 布局：`group_size` `padding` `line_gap` `center_y_ratio`
- 节奏：`intro_duration`（入场）`flip_duration`（翻转）`line_interval`（行间隔）`group_hold`（满组停留）
- 其它：`stroke_width` `shadow_opacity/offset` `trail_opacity`（运动残影）`edge_visible_ratio`（翻转后旧层露边比例）`max_chars_per_line` `background_mode`（keep/black）

> 四行翻转会在必要时延长输出以显示全部字幕，保留背景时可循环使用输入帧。详细规则见 [`four_line_flip_subtitles/README.md`](four_line_flip_subtitles/README.md)。

---

## 🔤 字体

`fonts/` 已内置 7 款字体：

| 字体 | 用途 |
|------|------|
| 思源黑体 SourceHanSansSC | 中文无衬线 |
| 思源宋体 SourceHanSerifSC / Noto Serif SC | 中文衬线 |
| 霞鹜文楷 LXGWWenKai | 中文楷体风 |
| 得意黑 SmileySans | 中文标题黑 |
| Inter | 英文无衬线 |
| JetBrains Mono | 英文等宽 |

需要更多字体：把 `.ttf/.otf` 放进 `fonts/` 目录，或运行 `fonts/download_fonts.sh`。节点会自动扫描该目录并出现在字体下拉框。

---

## ⚙️ 环境与性能

- 建议 Python 3.10 及以上、Pillow 10 及以上。项目依赖另有 jieba ≥ 0.42 和 hanlp ≥ 2.1。
- 字幕在 CPU 上绘制。输入输出张量和中间图像都占用内存。
- 以 1280 × 720、30 fps、RGB float32 计算，仅一秒输入帧就占约 316 MiB。拆分渲染时，每段字幕时间从零开始。

---

## 📄 许可证

[MIT](LICENSE) © liaowu

字体各自遵循原有许可，详见[字体说明](fonts/README.md)。
