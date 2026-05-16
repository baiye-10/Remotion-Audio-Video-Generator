---
name: "remotion-audio-video-generator"
description: "Collaboratively create professional videos using Remotion with an audio-driven workflow. This skill emphasizes deep user collaboration: discuss script, storyboard, visual style, music, and all details BEFORE generating anything. Confirm at every key milestone. Allow modifications to both audio and video after generation. Proactively research cooler visual effects. Trigger phrases: 'generate video with remotion', 'create video with audio sync', 'make video with TTS voiceover', 'build remotion video project', '制作视频', '生成视频', 'TTS配音视频'."
---

# Remotion Audio Video Generator

> **先讨论、再确认、后生成、可修改。
> **Discuss first, confirm next, generate last, modify anytime.**

![Version](https://img.shields.io/badge/version-2.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Remotion](https://img.shields.io/badge/Remotion-4.x-blueviolet)
![Platform](https://img.shields.io/badge/platform-Trae%20%7C%20Claude%20Code-yellow)

## 🎬 Overview

Build professional videos with perfect audio-video synchronization using Remotion. This skill is built on a deep collaboration workflow: discuss all details with the user first, confirm at every milestone, and allow modifications anytime.

**Core Philosophy:**
- 🤝 **Deep Collaboration**: Discuss everything before generating
- ✅ **Key Confirmations**: 6 critical confirmation milestones
- 🔄 **Modifiable Iteration**: Modify audio and video after generation
- 🚀 **Proactive Excellence**: Not just "good enough", strive for "awesome"

## 🎯 When to Use

Use this skill when you need to:
- ✅ Create short videos (1-5 minutes) with voiceover requiring perfect audio-video sync
- ✅ Use TTS (Edge TTS / TTSMaker) for voiceover and need video aligned with speech
- ✅ Develop videos in segments (opening/content/ending) with independent audio for each part
- ✅ Combine existing images/video footage into a complete video with voiceover
- ✅ Create series videos (tutorials, game dev logs, product intros) with reusable project templates
- ✅ Preview video effects in real-time while developing

## 🔑 Key Technique

### Antigravity Remotion Coding Standards

This skill follows **Antigravity** Remotion best practices:
1. **All animations use `useCurrentFrame()`**: No third-party animation libraries (framer-motion, react-spring) — they cause flickering and frame inconsistencies
2. **Use `staticFile()` for assets**: All images/audio/video in `public/` directory
3. **Use `interpolate()` for smooth transitions**: All numeric changes via `interpolate(frame, [start, end], [from, to])
4. **Use `<Sequence>` for timeline**: Wrap content segments
5. **Use `<Series>` for automatic sequencing**: `<Series>` + `<Series.Sequence>` auto-sequencing without manual offset
6. **Inline styles only**: No CSS files or styled-components
7. **Use `@remotion/google-fonts`**: Preload via `loadFont()`

### Audio-Driven Workflow

Traditional approach: write video first, estimate duration, sync issues. This skill uses audio-first:

```
Discussion → Script segmentation → Audio-script alignment confirmation → TTS audio generation → User preview confirmation
→ Extract duration → audio-timings.json → Remotion video → User preview → Render
```

### Three Core Techniques

1. **`audio-timings.json` Data-Driven**: All durations from JSON, not hard-coded
2. **`<Series>` Auto-Management**: `<Series>` component instead of manual frame offsets
3. **Audio-Video Separation**: `<Audio>` outside `<Series>` to avoid `ERR_ABORTED`

## 📋 Step-by-Step Workflow

### Phase 1: Deep Discussion & Confirmation 🤝

#### Step 1: Understand Requirements, Discuss All Details

Discuss everything with the user, **DO NOT SKIP ANYTHING**:

1. **Video topic & goal**: What is this video about? Target audience?
2. **Script content**: Complete voiceover text? User provides or need help writing?
3. **Segmentation logic**: How to split script? Topic for each segment?
4. **Visual style**: Color scheme, font choice, animation style, overall vibe
5. **Audio needs**: TTS voice preference, speaking speed, need BGM/sound effects?
6. **Asset inventory**: Existing asset filenames, assets needing AI generation?
7. **Video specs**: Resolution, FPS, target duration

**MUST use AskUserQuestion to confirm, user confirms before continuing.**

#### Step 2: Script Segmentation & Audio-Script Alignment

Split complete voiceover by content logic, show for each segment: topic, script, estimated duration, corresponding assets.

**User confirms segmentation plan before continuing.**

#### Step 3: Confirm Audio-Script Alignment

Before generating audio, show audio config per segment (voice, speed).

**User confirms audio config before generating audio.**

### Phase 2: Audio Generation & Confirmation 🔊

#### Step 4: Generate TTS Audio

Use Edge TTS to generate audio per segment, save to `public/`:

```python
import edge_tts

segments = {
    "part1": "Welcome to 0基础小白AI开发game...",
    "part2": "大体玩法是这样的...",
}

for name, text in segments.items():
    communicate = edge_tts.Communicate(text, voice="zh-CN-YunxiNe")
    await communicate.save(f"public/{name}.mp3")
```

#### Step 5: User Preview Confirmation ⭐

**After generating audio, MUST let user preview**: Voice okay? Speed okay? Pronunciation okay? Need regeneration?

**User confirms audio before continuing.**

#### Step 6: Extract Audio Durations, Generate audio-timings.json

```python
import os, json
from mutagen.mp3 import MP3

PUBLIC_DIR = "public"
OUTPUT_FILE = "src/audio-timings.json"
FPS = 30
BUFFER_SEC = 0.5

timings = {}
for i in range(1, 6):
    filepath = os.path.join(PUBLIC_DIR, f"part{i}.mp3")
    if os.path.exists(filepath):
        audio = MP3(filepath)
        duration_sec = audio.info.length
        duration_with_buffer = duration_sec + BUFFER_SEC
        duration_frames = int(duration_with_buffer * FPS)
        timings[f"part{i}"] = {
            "audio_file": f"part{i}.mp3",
            "audio_duration_sec": round(duration_sec, 3),
            "video_duration_sec": round(duration_with_buffer, 2),
            "video_duration_frames": duration_frames,
            "fps": FPS,
            "buffer_sec": BUFFER_SEC
        }

total_frames = sum(t["video_duration_frames"] for t in timings.values())
timings["_total"] = {
    "duration_frames": total_frames,
    "duration_sec": round(total_frames / FPS, 2)
}

with open(OUTPUT_FILE, "w", encoding="utf-8") as f:
    json.dump(timings, f, indent=2, ensure_ascii=False)
```

### Phase 3: Project Setup & Video Development 🎬

#### Step 7: Initialize Remotion Project

```bash
npx create-video@latest my-video
cd my-video
npm install @remotion/google-fonts
```

#### Step 8: Configure tsconfig.json

**MUST enable `resolveJsonModule`:

```json
{ "compilerOptions": { "resolveJsonModule": true } }
```

#### Step 9: Write Shared Components shared.tsx

Based on confirmed visual style. Follow Antigravity standards: **inline styles, `@remotion/google-fonts`, `useCurrentFrame()` + `interpolate()` animations.

Core exports:
- `COLORS`: Color scheme object
- `useGameFont()`: Font loading hook
- `GameText`: Unified text component (with text shadow)
- `CenterContainer`: Flex centering container

#### Step 10: Write Main Video Component FullVideo.tsx

Follow Antigravity standards: **`<Series>` auto-sequence, `<Audio>` outside `<Series>`**.

Structure template:
```tsx
<AbsoluteFill style={{backgroundColor: '#0a0a0f'}}>
  <Series>
    <Series.Sequence durationInFrames={timings.part1.video_duration_frames}>
      <Part1Welcome />
    </Series.Sequence>
    {/* ... other Parts */}
  </Series>

  <Sequence from={0} durationInFrames={timings.part1.video_duration_frames}>
    <Audio src={staticFile(timings.part1.audio_file)} volume={0.8} />
  </Sequence>
  {/* ... other audio, `from` offset = sum of previous Part frames */}
</AbsoluteFill>
```

#### Step 11: Write Each Part Component

Follow Antigravity standards: **`useCurrentFrame()` + `interpolate()` animations, `staticFile()` for assets, `objectFit: 'contain'` + `maxHeight` for images.

**After completing EACH Part, MUST preview and ask user:
- "How's this look? Need changes?"
- "Animation speed okay?"
- "Image position/size okay?"

#### Step 12: Register Composition (index.tsx)

Register FullVideo as complete video, each Part can also be registered separately for debugging. **MUST call `registerRoot(RemotionRoot)`**.

### Phase 4: Preview, Modify & Render 🎯

#### Step 13: Full Video Preview & Confirmation

```bash
npm run dev
```

**After full video preview, MUST ask user: overall effect, need changes, audio-video sync okay?

#### Step 14: Modify Based on User Feedback

| Modification Type | Action | Follow-up |
|-------------------|--------|-----------|
| Modify audio | Regenerate TTS → Re-run Python script | Re-preview & confirm |
| Modify images | Adjust width/maxHeight/objectFit | Re-preview & confirm |
| Modify subtitles | Adjust timeline | Re-preview & confirm |
| Modify style | Modify COLORS/fonts/animations | Re-preview & confirm |
| Modify structure | Add/remove Parts → Update FullVideo | Re-preview & confirm |

**After EACH modification, MUST re-preview & confirm until user satisfied.**

#### Step 15: Render Final Video

```bash
npx remotion render FullVideo output.mp4
```

User can request changes anytime: request → locate issue → modify → re-preview → confirm → loop until satisfied.

## 💡 Concrete Examples

### Example 1: Game Dev Log Video

**User Input**: "Help me make a game development log video"

**Execution Flow**:
1. 🤝 **Discussion**: Ask about video topic, script, visual style, TTS voice, asset inventory
2. 🤝 **Confirm script segmentation**: Show segmentation plan, user confirms
3. 🤝 **Confirm audio config**: Show audio-script alignment, user confirms
4. 🔊 **Generate audio**: Edge TTS generates MP3 files
5. 🤝 **User preview**: Confirm voice and speed
6. 📊 **Generate audio-timings.json**: Python script extracts durations
7. 🎬 **Write video components**: Preview after each Part
8. 🎯 **Full preview**: User confirms final effect
9. 🔄 **Modify iteration**: Adjust based on feedback
10. 📤 **Render output**

### Example 2: Modifying Existing Video

**User Input**: "Part2 image out of bounds, audio too fast"

**Execution Flow**:
1. 📍 Locate issue → 🔧 Adjust image size → 🔊 Regenerate audio → 📊 Update audio-timings.json → 🎯 Preview confirm → 📤 Re-render

### Example 3: Adding BGM

**User Input**: "Add background music to the video"

**Execution Flow**:
1. 🤝 Discuss BGM requirements: genre, volume, source
2. 📁 Place BGM file in `public/`
3. 📝 Add `<Audio>` in FullVideo.tsx at top level with volume 0.1-0.2
4. 🎯 Preview confirm
5. 📤 Re-render

## ✅ Best Practices

### Do ✅
- **Follow all 6 confirmation milestones**: None can be skipped
- **Always generate audio first**: Audio duration first, then video code
- **Follow Antigravity coding standards**: `useCurrentFrame()` drives animations, `staticFile()` for assets, `interpolate()` smooth transitions, inline styles, no third-party animation libraries
- **Images use `objectFit: 'contain'` + `maxHeight`**: Prevent out of bounds
- **Audio outside `<Series>`**: Avoid `ERR_ABORTED` sequence crash
- **0.5s buffer at end of each segment**: `BUFFER_SEC = 0.5
- **No subtitles when images have text**: Avoid duplicate visual info
- **Shared components unified management**: Colors, fonts, centering containers in `shared.tsx`
- **Proactively pursue better visual effects**: Not just "good enough", strive for "awesome"
- **After modifying audio MUST re-run generate_audio_timings.py
- **BGM volume lower than voiceover**: 0.1-0.2, don't overpower

### Avoid ❌
- **Don't skip confirmation milestones**
- **Don't hardcode video durations**: Use `audio-timings.json` data-driven
- **Don't manually calculate frame offsets**: Use `<Series>` auto-sequence
- **Don't put `<Audio>` inside `<Series.Sequence>`**
- **Don't use third-party animation libraries** (framer-motion, react-spring): Flicker in Remotion
- **Don't use CSS files or styled-components**: All styles inline
- **Don't use PowerShell replace on Chinese files**: Breaks UTF-8
- **Don't set `width` without `maxHeight`**: Landscape images easy to exceed screen height
- **Don't assume**: Ask user first when in doubt

## ⚠️ Error Handling

| Error | Cause | Solution |
|-------|-------|----------|
| `ERR_ABORTED` loading audio/video | Known Remotion Studio preview issue | Doesn't affect render, verify with `npx remotion render` |
| `Cannot find module './audio-timings.json'` | tsconfig missing `resolveJsonModule` | Add `"resolveJsonModule": true |
| `Waiting for registerRoot() to get called` | index.tsx missing `registerRoot()` | Add `registerRoot(RemotionRoot)` |
| Image out of screen | Only `width` no `maxHeight` | Add `maxHeight` + `objectFit: 'contain'` |
| Subtitle sync off | Manual estimate | Remove subtitles where images have text, or use Edge TTS WordBoundary |
| Video only 1 second | Selected single Part instead of FullVideo in Studio | Confirm "FullVideo" composition selected |
| Chinese garbled | PowerShell replace broke UTF-8 | Use Write tool directly |
| Font module export error | Google Fonts import wrong | Use `import {fontFamily, loadFont} from '@remotion/google-fonts/FontName'` |
| Video duration wrong after audio change | Didn't re-run generate_audio_timings.py | MUST re-run Python after modifying audio |

## 📌 Limitations

- **Remotion Studio preview audio issue: `ERR_ABORTED` is known, render works fine
- **Video embedding**: Remotion `<Video>` component doesn't support pause/loop
- **Audio extraction depends on mutagen: `pip install mutagen`, WAV not supported
- **Subtitle precision**: Edge TTS WordBoundary returns word-level, Chinese segmentation may need manual adjustment

## 📚 Reference

1. **Remotion Official Docs**: https://www.remotion.dev/docs/
2. **Remotion Series Component**: https://www.remotion.dev/docs/series
3. **Remotion Audio Component**: https://www.remotion.dev/docs/audio
4. **Edge TTS Python**: https://github.com/rany2/edge-tts
5. **mutagen Audio Metadata**: https://mutagen.readthedocs.io/
6. **@remotion/google-fonts**: https://www.remotion.dev/docs/google-fonts
7. **Antigravity Remotion Best Practices**: Project doc `video-generator/ANTIGRAVITY_SETUP.md`
8. **Trae Skills**: https://docs.trae.ai/skills
9. **GitHub Skills Collection**: https://github.com/arxiv-claude-skills

---

**记住：先讨论、再确认、后生成、可修改！**

**Remember: Discuss first, confirm next, generate last, modify anytime!**
