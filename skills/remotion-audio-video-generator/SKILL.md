---
name: "remotion-audio-video-generator"
description: "Collaboratively create professional videos using Remotion with an audio-driven workflow. This skill emphasizes deep user collaboration: discuss script, storyboard, visual style, music, and all details BEFORE generating anything. Confirm at every key milestone. Allow modifications to both audio and video after generation. Proactively research cooler visual effects. Trigger phrases: 'generate video with remotion', 'create video with audio sync', 'make video with TTS voiceover', 'build remotion video project', '制作视频', '生成视频'."
---

# Remotion Audio-Video Generator

基于"深度协作 + 音频驱动"工作流，使用 Remotion 框架与用户共同创作音视频完美同步的专业视频。

**核心理念：先讨论、再确认、后生成、可修改。**

## When to Use

- 需要制作带配音的短视频（1-5分钟），要求音视频精确同步
- 使用 TTS（Edge TTS / TTSMaker 等）生成配音，需要视频画面与语音对齐
- 需要分段开发视频内容（开场/正文/结尾），每段独立音频
- 已有图片、视频素材，需要组合成带配音的完整视频
- 制作系列视频（如教程、游戏开发日志、产品介绍），需要可复用的项目模板
- 需要实时预览视频效果，边开发边调整

## 🤝 协作原则（最高优先级）

本 Skill 的核心不是"自动生成"，而是"与用户深度协作"。以下原则凌驾于所有技术流程之上：

### 原则1：先讨论，再动手

**禁止**在未与用户充分讨论的情况下直接开始生成。必须先确认：

| 讨论项 | 必须确认的内容 |
|--------|---------------|
| 📝 脚本 | 完整配音文字、分段逻辑、每段主题 |
| 🎬 分镜 | 每段画面的内容、顺序、转场方式 |
| 🎨 视觉风格 | 配色方案、字体选择、动画风格、整体氛围 |
| 🎵 音频 | TTS声音选择、语速、是否需要背景音乐 |
| 📐 视频规格 | 分辨率、帧率、目标时长 |
| 🖼️ 素材 | 已有哪些图片/视频素材，哪些需要生成 |

### 原则2：每个关键节点必须用户确认

```
讨论确认 → 用户✅ → 才能进入下一步
```

**6个关键确认节点**：

1. **脚本分段确认**：脚本内容和分段方式，用户说"OK"才能继续
2. **音频-脚本对齐确认**：生成音频前，展示每段脚本与音频的对应关系，用户确认
3. **音频效果确认**：生成音频后，让用户试听，确认声音和语速
4. **视觉风格确认**：展示配色方案和字体选择，用户确认
5. **每个Part预览确认**：每完成一个Part，预览后问用户"效果行不行？需不需要修改？"
6. **完整视频确认**：全部组合后，渲染预览，用户确认最终效果

### 原则3：生成后可修改

用户可以随时要求修改：

- **修改音频**：更换TTS声音、调整语速、重新生成某段配音
- **修改视频**：调整图片大小/位置、更换素材、修改动画效果
- **修改字幕**：调整字幕时间、内容、样式
- **修改风格**：更换配色、字体、动画风格
- **修改结构**：增删Part、调整顺序

修改音频后，必须重新运行 `generate_audio_timings.py` 更新 `audio-timings.json`，视频时长自动适配。

### 原则4：主动追求更好的视觉效果

- **主动研究**：遇到视觉效果问题时，主动搜索更好的实现方案（CSS动画、Remotion特效、配色工具等）
- **主动建议**：在制作过程中，如果发现可以做得更酷炫的地方，主动向用户建议
- **主动提问**：对用户需求有任何疑问，或对视频创作有不确定的地方，第一时间与用户沟通
- **主动优化**：不满足于"能用"，要追求"好看"

### 原则5：透明沟通

- 每次操作前告知：我要做什么、为什么这么做
- 遇到问题第一时间反馈，不隐瞒
- 如果某个效果不确定用户是否满意，主动询问

## Key Technique

### Antigravity Remotion 编码规范

本 Skill 遵循 **Antigravity** 的 Remotion 最佳实践。Antigravity 是一套用于 AI + Remotion 视频生成的技能/指南，核心规范：

1. **所有动画用 `useCurrentFrame()` 驱动**：禁用第三方动画库（如 framer-motion、react-spring），它们在 Remotion 中会导致闪烁和帧不一致
2. **用 `staticFile()` 引用素材**：所有图片、音频、视频素材放在 `public/` 目录，用 `staticFile('filename')` 引用
3. **用 `interpolate()` 实现平滑过渡**：所有数值变化通过 `interpolate(frame, [start, end], [from, to])` 实现
4. **用 `<Sequence>` 控制时间轴**：每个内容段落用 `<Sequence from={start} durationInFrames={len}>` 包裹
5. **用 `<Series>` 自动排列**：连续的段落用 `<Series>` + `<Series.Sequence>` 自动排列，无需手动计算偏移量
6. **样式全部内联**：Remotion 组件使用 `style={{}}` 内联样式，不使用 CSS 文件或 styled-components
7. **字体用 `@remotion/google-fonts`**：通过 `loadFont()` 预加载，`fontFamily` 获取字体名

### 字幕时间戳生成（Edge TTS WordBoundary）

Edge TTS 支持返回每个词的时间边界，可用于生成精准字幕：

```python
import edge_tts
import json

async def generate_subtitles(text, voice="zh-CN-YunxiNe", output="subtitles.json"):
    communicate = edge_tts.Communicate(text, voice)
    subtitles = []
    async for chunk in communicate.stream():
        if chunk["type"] == "WordBoundary":
            subtitles.append({
                "text": chunk["text"],
                "offset_ms": chunk["offset"] / 10000,
                "duration_ms": chunk["duration"] / 10000
            })
    with open(output, "w", encoding="utf-8") as f:
        json.dump(subtitles, f, indent=2, ensure_ascii=False)
```

在 Part 组件中使用：

```tsx
import subtitles from './subtitles.json';

const frame = useCurrentFrame();
const currentSub = subtitles.find(
  s => frame >= s.offset_ms / 1000 * FPS && frame < (s.offset_ms + s.duration_ms) / 1000 * FPS
);
```

### 背景音乐集成

在 FullVideo.tsx 中添加全局背景音乐，放在最外层 `<AbsoluteFill>` 内：

```tsx
<Audio src={staticFile('bgm.mp3')} volume={0.15} loop />
```

注意：BGM 音量需远低于配音（0.1-0.2），避免盖过人声。

### 音频驱动（Audio-Driven）工作流

传统方式是先写视频代码再生成音频，时长靠估算，导致音视频不同步。本 Skill 采用音频驱动的流程：

```
讨论确认 → 脚本分段 → 音频-脚本对齐确认 → TTS生成音频 → 用户试听确认
→ Python提取时长 → audio-timings.json → Remotion视频组件 → 用户预览确认 → 渲染输出
```

### 三大核心技术

1. **`audio-timings.json` 数据驱动**：所有视频时长从 JSON 文件读取，而非硬编码。音频时长变化时，只需重新运行 Python 脚本，视频自动适配。

2. **`<Series>` 自动序列管理**：使用 Remotion 的 `<Series>` 组件替代手动帧偏移量计算，每个 `<Series.Sequence>` 的 `durationInFrames` 从 JSON 读取。

3. **音频与视频分离放置**：`<Audio>` 组件放在 `<Series>` 外部的独立 `<Sequence>` 中，避免音频加载失败导致整个序列崩溃（Remotion Studio 预览模式的 `ERR_ABORTED` 已知问题）。

### 项目架构

```
project/
├── src/
│   ├── FullVideo.tsx          # 主视频组件，<Series> + <Audio>
│   ├── Part1-Welcome.tsx      # 分段视频组件
│   ├── Part2-Content.tsx
│   ├── ...                    # 按需增加
│   ├── shared.tsx             # 共享组件（COLORS, GameText, CenterContainer等）
│   ├── audio-timings.json     # ⭐ 音频时长数据中枢
│   └── index.tsx              # Remotion入口，注册所有Composition
├── public/
│   ├── part1.mp3              # TTS生成的音频
│   ├── part2.mp3
│   ├── ...                    # 图片、视频素材
├── scripts/
│   ├── generate_audio.py      # Edge TTS音频生成脚本
│   └── generate_audio_timings.py  # ⭐ 自动提取音频时长→JSON
└── tsconfig.json              # 必须启用 resolveJsonModule
```

## Step-by-Step Workflow

### Phase 1：深度讨论与确认 🤝

#### Step 1: 了解需求，讨论所有细节

与用户充分讨论以下内容，**不要跳过任何一项**：

1. **视频主题与目标**：这个视频要讲什么？目标受众是谁？
2. **脚本内容**：完整配音文字是什么？用户提供还是需要协助撰写？
3. **分段逻辑**：脚本如何分段？每段的主题是什么？
4. **视觉风格**：配色方案、字体选择、动画风格、整体氛围
5. **音频需求**：TTS声音偏好、语速、是否需要背景音乐/音效
6. **素材清单**：已有素材文件名、需要AI生成的素材
7. **视频规格**：分辨率、帧率、目标时长

**必须使用 AskUserQuestion 工具与用户确认以上内容，用户确认后才能进入下一步。**

#### Step 2: 脚本分段与音频-脚本对齐

将完整配音文字按内容逻辑分段，展示每段的：主题、脚本内容、预计时长、对应素材

**用户确认分段方案后，才能继续。**

#### Step 3: 确认音频-脚本对齐

在生成音频前，向用户展示每段脚本对应的音频配置（声音、语速）

**用户确认音频配置后，才能生成音频。**

### Phase 2：音频生成与确认 🔊

#### Step 4: 生成 TTS 音频

使用 Edge TTS 为每段脚本生成音频，保存到 `public/` 目录：

```python
import edge_tts

segments = {
    "part1": "欢迎来到0基础小白AI开发game...",
    "part2": "大体玩法是这样的...",
}

for name, text in segments.items():
    communicate = edge_tts.Communicate(text, voice="zh-CN-YunxiNe")
    await communicate.save(f"public/{name}.mp3")
```

#### Step 5: 用户试听确认 ⭐

**生成音频后，必须让用户试听**：声音、语速、发音是否满意？是否需要重新生成？

**用户确认音频效果后，才能继续。**

#### Step 6: 提取音频时长，生成 audio-timings.json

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

### Phase 3：项目搭建与视频开发 🎬

#### Step 7: 初始化 Remotion 项目

```bash
npx create-video@latest my-video
cd my-video
npm install @remotion/google-fonts
```

#### Step 8: 配置 tsconfig.json

必须启用 `resolveJsonModule`：

```json
{ "compilerOptions": { "resolveJsonModule": true } }
```

#### Step 9: 编写共享组件 shared.tsx

根据用户确认的视觉风格编写。遵循 Antigravity 规范：**样式全部内联、字体用 `@remotion/google-fonts`、动画用 `useCurrentFrame()` + `interpolate()`**。

核心导出：
- `COLORS`：配色方案对象
- `useGameFont()`：字体加载 hook
- `GameText`：统一文本组件（带文字阴影）
- `CenterContainer`：flex 居中容器

#### Step 10: 编写主视频组件 FullVideo.tsx

遵循 Antigravity 规范：**`<Series>` 自动排列视频、`<Audio>` 放在 `<Series>` 外部**。

结构模板：
```tsx
<AbsoluteFill style={{backgroundColor: '#0a0a0f'}}>
  <Series>
    <Series.Sequence durationInFrames={timings.part1.video_duration_frames}>
      <Part1Welcome />
    </Series.Sequence>
    {/* ... 其他Part */}
  </Series>

  <Sequence from={0} durationInFrames={timings.part1.video_duration_frames}>
    <Audio src={staticFile(timings.part1.audio_file)} volume={0.8} />
  </Sequence>
  {/* ... 其他音频，from偏移量 = 前面所有Part帧数之和 */}
</AbsoluteFill>
```

#### Step 11: 编写各 Part 组件

遵循 Antigravity 规范：**动画用 `useCurrentFrame()` + `interpolate()`、素材用 `staticFile()`、图片用 `objectFit: 'contain'` + `maxHeight`**。

**每完成一个 Part，必须预览并询问用户：**
- "效果行不行？需不需要修改？"
- "动画速度合适吗？"
- "图片位置和大小可以吗？"

#### Step 12: 注册 Composition（index.tsx）

注册 FullVideo 为完整视频，每个 Part 也可单独注册方便调试。**必须调用 `registerRoot(RemotionRoot)`**。

### Phase 4：预览、修改与渲染 🎯

#### Step 13: 完整视频预览与确认

```bash
npm run dev
```

**预览完整视频后，必须询问用户：**整体效果、是否需要修改、音画是否同步

#### Step 14: 根据用户反馈修改

| 修改类型 | 操作 | 后续 |
|----------|------|------|
| 修改音频 | 重新生成TTS → 重新运行Python脚本 | 重新预览确认 |
| 修改图片 | 调整width/maxHeight/objectFit | 重新预览确认 |
| 修改字幕 | 调整时间轴 | 重新预览确认 |
| 修改风格 | 修改COLORS/字体/动画 | 重新预览确认 |
| 修改结构 | 增删Part → 更新FullVideo | 重新预览确认 |

**每次修改后，必须重新预览并确认，直到用户满意。**

#### Step 15: 渲染最终视频

```bash
npx remotion render FullVideo output.mp4
```

用户随时可以要求修改，流程：提出需求 → 定位问题 → 执行修改 → 重新预览 → 用户确认 → 循环直到满意

## Concrete Examples

### Example 1: 制作游戏开发日志视频

**用户输入**："帮我制作一个游戏开发日志视频"

**执行流程**：
1. 🤝 **讨论**：询问视频主题、脚本、视觉风格、TTS声音、素材清单
2. 🤝 **确认脚本分段**：展示分段方案，用户确认
3. 🤝 **确认音频配置**：展示音频-脚本对齐，用户确认
4. 🔊 **生成音频**：Edge TTS 生成MP3文件
5. 🤝 **用户试听**：确认声音和语速
6. 📊 **生成audio-timings.json**：Python脚本提取时长
7. 🎬 **编写视频组件**：每完成一个Part就预览确认
8. 🎯 **完整预览**：用户确认最终效果
9. 🔄 **修改迭代**：根据用户反馈调整
10. 📤 **渲染输出**

### Example 2: 修改已有视频

**用户输入**："Part2图片超出屏幕了，音频语速太快了"

**执行流程**：
1. 📍 定位问题 → 🔧 修改图片尺寸 → 🔊 重新生成音频 → 📊 更新audio-timings.json → 🎯 预览确认 → 📤 重新渲染

## Best Practices

### Do ✅

- **遵循6个确认节点**：缺一不可（见协作原则2）
- **音频永远先生成**：先有音频时长，再写视频代码
- **遵循 Antigravity 编码规范**：`useCurrentFrame()` 驱动动画、`staticFile()` 引用素材、`interpolate()` 平滑过渡、样式内联、禁用第三方动画库
- **图片使用 `objectFit: 'contain'` + `maxHeight`**：防止超出屏幕
- **音频放在 `<Series>` 外部**：避免 `ERR_ABORTED` 导致序列崩溃
- **每段末尾加 0.5 秒缓冲**：`BUFFER_SEC = 0.5`
- **图片有文字时不显示字幕**：避免视觉信息重复
- **共享组件统一管理**：颜色、字体、居中容器等放在 `shared.tsx`
- **主动追求更酷炫的效果**：不满足于"能用"，要追求"好看"
- **修改音频后必须重新运行generate_audio_timings.py**
- **BGM 音量低于配音**：0.1-0.2，避免盖过人声

### Avoid ❌

- **不要跳过确认节点**
- **不要硬编码视频时长**：用 `audio-timings.json` 数据驱动
- **不要手动计算帧偏移量**：用 `<Series>` 自动排列
- **不要把 `<Audio>` 放在 `<Series.Sequence>` 内部**
- **不要用第三方动画库**（framer-motion、react-spring等）：在 Remotion 中会闪烁
- **不要用 CSS 文件或 styled-components**：样式全部内联
- **不要用 PowerShell 的 replace 命令修改中文文件**：会破坏 UTF-8 编码
- **不要用 `width` 不设 `maxHeight`**：横向图片容易超出屏幕高度
- **不要自作主张**：有疑问第一时间问用户

## Error Handling

| 错误 | 原因 | 解决方案 |
|------|------|----------|
| `ERR_ABORTED` 加载音频/视频失败 | Remotion Studio 预览模式已知问题 | 不影响渲染输出，用 `npx remotion render` 验证 |
| `Cannot find module './audio-timings.json'` | tsconfig 未启用 `resolveJsonModule` | 添加 `"resolveJsonModule": true` |
| `Waiting for registerRoot() to get called` | index.tsx 未调用 `registerRoot()` | 添加 `registerRoot(RemotionRoot)` |
| 图片超出屏幕 | 只设了 `width` 没设 `maxHeight` | 添加 `maxHeight` + `objectFit: 'contain'` |
| 字幕与音频不同步 | 字幕时间轴是手动估算的 | 移除图片已有文字部分的字幕，或用 Edge TTS WordBoundary |
| 视频只有1秒 | 在 Remotion Studio 选了单个 Part 而非 FullVideo | 确认选择 "FullVideo" composition |
| 中文乱码 | PowerShell replace 破坏 UTF-8 | 用 Write 工具直接写入文件 |
| 字体模块导出错误 | Google Fonts 导入方式不对 | 用 `import {fontFamily, loadFont} from '@remotion/google-fonts/FontName'` |
| 修改音频后视频时长不对 | 未重新运行generate_audio_timings.py | 修改音频后必须重新运行Python脚本 |

## Limitations

- **Remotion Studio 预览音频问题**：`ERR_ABORTED` 是已知问题，渲染输出正常
- **视频片段嵌入**：Remotion 的 `<Video>` 组件不支持暂停/循环控制
- **音频时长提取依赖 mutagen**：需要 `pip install mutagen`，不支持 WAV 格式
- **字幕精度**：Edge TTS WordBoundary 返回的是词级别时间戳，中文分词粒度可能不够细，复杂句子可能需要手动微调

## Reference

1. **Remotion 官方文档**: https://www.remotion.dev/docs/
2. **Remotion Series 组件**: https://www.remotion.dev/docs/series
3. **Remotion Audio 组件**: https://www.remotion.dev/docs/audio
4. **Edge TTS Python**: https://github.com/rany2/edge-tts
5. **mutagen 音频元数据**: https://mutagen.readthedocs.io/
6. **@remotion/google-fonts**: https://www.remotion.dev/docs/google-fonts
7. **Antigravity Remotion 最佳实践**: 项目内文档 `video-generator/ANTIGRAVITY_SETUP.md`
