# remotion-audio-video-generator

A Claude/Trae skill for collaboratively creating professional videos using Remotion with an audio-driven workflow — TTS voiceover, precise audio-video sync, and iterative user confirmation at every milestone.

## What It Does

- **Audio-driven workflow**: Generate TTS audio first, then build video to match — no more guessing durations
- **Deep collaboration**: Discuss script, storyboard, visual style, and music BEFORE generating anything
- **6 confirmation milestones**: Script → Audio-script alignment → Audio effect → Visual style → Per-part preview → Final video
- **Post-generation editing**: Modify audio, video, subtitles, style, or structure at any time
- **Antigravity best practices**: `useCurrentFrame()` animations, `staticFile()` assets, `<Series>` auto-sequencing

## Installation

1. Clone this repo or download the `skills/` folder
2. Copy `skills/remotion-audio-video-generator/` into your `.trae/skills/` directory
3. Restart Trae — the skill will auto-trigger when you say things like "generate video with remotion" or "制作视频"

## Usage

Just say:
- "Generate video with remotion"
- "Create video with audio sync"
- "Make video with TTS voiceover"
- "制作视频" / "生成视频"

## Key Technical Stack

- **Remotion**: React-based video framework
- **Edge TTS**: Text-to-speech with WordBoundary timestamps
- **audio-timings.json**: Data-driven duration management
- **Antigravity conventions**: Best practices for AI + Remotion video generation

## License

MIT
