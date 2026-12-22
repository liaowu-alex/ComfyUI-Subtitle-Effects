# ComfyUI Subtitle Effects

[![English](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-Subtitle-Effects@d850bb1197a4221f02664d242b68a60eb6e41d66/lang-en-active.svg)](#comfyui-subtitle-effects "English") [![简体中文](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-Subtitle-Effects@d850bb1197a4221f02664d242b68a60eb6e41d66/lang-zh.svg)](README.zh-CN.md#comfyui-字幕动效 "切换到简体中文") &nbsp; ![ComfyUI Video · Captions 4 effects · License MIT](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-Subtitle-Effects@2e586408bda6ca76cc00018146ccae76fcb25367/badges.svg)

Animate captions in ComfyUI. Compare four styles on the same six words, then switch effects without retyping your cues.

[Quick start](#quick-start) · [Join Discord](https://discord.gg/p4U8vnY5ET) · [Report an issue](https://github.com/liaowu-alex/ComfyUI-Subtitle-Effects/issues)

![One word arrives each second over a night sky. Spring Pop, Cascade Scroller, Speed Stretch and Four-Line Flip share the same cues.](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-Subtitle-Effects@2e586408bda6ca76cc00018146ccae76fcb25367/demo.gif)

[Demo · 6 s MP4](https://github.com/liaowu-alex/ComfyUI-Subtitle-Effects/blob/2e586408bda6ca76cc00018146ccae76fcb25367/demo.mp4) · [Clip and workflow ZIP](https://github.com/liaowu-alex/ComfyUI-Subtitle-Effects/archive/2e586408bda6ca76cc00018146ccae76fcb25367.zip) · [Settings for all four effects](https://github.com/liaowu-alex/ComfyUI-Subtitle-Effects/blob/2e586408bda6ca76cc00018146ccae76fcb25367/settings.json)

## Workflow

![Load Video feeds Get Video Components. Spring Pop combines its frames with Subtitle Source and sends the result to Create Video at 24 fps.](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-Subtitle-Effects@2e586408bda6ca76cc00018146ccae76fcb25367/workflow.jpg)

[Spring Pop workflow JSON](https://github.com/liaowu-alex/ComfyUI-Subtitle-Effects/blob/2e586408bda6ca76cc00018146ccae76fcb25367/spring-pop.json) · [Background clip](https://github.com/liaowu-alex/ComfyUI-Subtitle-Effects/blob/2e586408bda6ca76cc00018146ccae76fcb25367/stars.mp4)

To recreate the **top-left** panel, save `stars.mp4` in `ComfyUI/input/`, open the workflow and select the clip. Keep the source, effect and encoder at **24 fps**. Reuse the same subtitle data to try the other effects.

## Quick start

Activate ComfyUI's Python environment and run these commands from the ComfyUI installation directory.

```bash
cd custom_nodes
git clone https://github.com/liaowu-alex/ComfyUI-Subtitle-Effects.git
python -m pip install "Pillow>=10" "jieba>=0.42" "hanlp>=2.1"
```

Restart ComfyUI and look under **Subtitle Effects**.

### Try a separate three-second clip at 30 fps

1. Load a 90-frame clip at 30 fps. Connect **Load Video** to **Get Video Components**, then send its `IMAGE` batch to **Per-Character Spring Pop**.
2. Add **Subtitle Source**, leave `format` on `auto` and paste both lines into `text`.

   ```text
   (0.0, 1.5) Wait for it.
   (1.5, 3.0) Here we go!
   ```

3. Connect the source's `subtitle_data` output to the effect's matching input. Set both nodes to **30 fps**.
4. Send the effect's `IMAGE` output to a video encoder at **30 fps**. The second caption starts at frame 45, counting from zero.

The effect outputs frames. Route audio from the original video to your encoder separately.

## Choose an effect

| Node | Motion | Try adjusting |
| --- | --- | --- |
| Per-Character Spring Pop | Letters bounce in one at a time. | `stagger_delay` defaults to 0.05 seconds. Lower it for short cues. |
| Audio Cascade Scroller | Lines scroll past an indicator that follows the active cue. | `transition_duration` defaults to 0.6 seconds. |
| Speed Light Stretch | Each caption slides into focus with a horizontal stretch and motion blur. | `duration` defaults to 0.25 seconds. |
| [Four-Line Flip Subtitle](four_line_flip_subtitles/README.md) | Lines stack, then the previous groups flip together. | `group_size` defaults to 4. Set `highlight_words` for emphasis. |

Four-Line Flip can extend the output to finish the animation and cycle through the input frames as a background. Check the output length before combining it with audio.

## Timing and input order

**Subtitle Source** detects pasted SRT, bracketed timestamps, JSON, CSV and plain text. Plain text gets three seconds per line by default. Set a positive `total_duration` to divide time in proportion to each line's character count.

An existing file in `srt_path` takes priority over pasted text. In `auto` mode, the source reads that file as SRT. Choose the format explicitly for other file types. Check the `preview` output to verify the timing.

The effects prefer a nonempty `subtitle_data` connection, then an SRT file, then their own `text`. Four-Line Flip treats its local text as prose. For timed cues, use **Subtitle Source**. Insert **Subtitle Text Replace** before the effect for literal or regex replacements and punctuation cleanup.

## Dependencies and license

Use Python 3.10+ with ComfyUI's PyTorch and NumPy. Pillow draws text on the CPU. The scroller uses HanLP for Chinese sentence splitting and falls back to jieba if HanLP fails to load.

One second of 720p RGB frames at 30 fps takes about 316 MiB as a float32 input tensor alone. For long clips, render shorter batches and shift the cue times to start at zero for each batch.

Add your own TTF or OTF files to `fonts/` and restart ComfyUI. The code uses the [MIT license](LICENSE). Bundled fonts retain their [individual licenses](fonts/README.md).
