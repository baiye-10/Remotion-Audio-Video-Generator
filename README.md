# Remotion Audio Video Generator 🎬

> **先讨论、再确认、后生成、可修改。**
> **Discuss first, confirm next, generate last, modify anytime.**

[![Version](https://img.shields.io/badge/version-2.0.0-blue)](https://github.com/yourusername/remotion-audio-video-generator)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Remotion](https://img.shields.io/badge/Remotion-4.x-blueviolet)](https://www.remotion.dev)
[![Platform](https://img.shields.io/badge/platform-Trae%20%7C%20Claude%20Code-yellow)](https://docs.trae.ai/skills)

## 🌟 简介

Remotion Audio Video Generator 是一个基于"深度协作 + 音频驱动"工作流的专业视频生成技能。它可以帮助你：

- 🎬 **制作音视频完美同步的专业视频**
- 🎤 **使用TTS自动生成配音**
- 🔄 **支持随时修改和迭代**
- 🎨 **丰富的视觉效果和动画**

## 🚀 核心特性

| 特性 | 说明 |
|------|------|
| **深度协作** | 先讨论所有细节，再动手生成 |
| **6个关键确认节点** | 每个里程碑都需要用户确认 |
| **音频驱动工作流** | 先生成音频，再根据时长制作视频 |
| **可修改迭代** | 生成后可随时修改音频和视频 |
| **Antigravity规范** | 遵循Remotion最佳实践编码 |

## 📁 快速开始

### 安装

1. 将 `remotion-audio-video-generator` 文件夹复制到你的项目 `.trae/skills/` 目录
2. 或使用Trae技能管理器安装

### 使用方法

在Trae/Claude Code中，只需说：

- **"制作一个视频"** - 开始视频制作流程
- **"生成TTS配音视频"** - 使用TTS生成配音
- **"修改这个视频"** - 修改现有视频项目

### 依赖环境

```bash
# 安装依赖
npm install remotion @remotion/google-fonts
pip install edge-tts mutagen
```

## 🎯 使用场景

- ✅ 制作带配音的短视频（1-5分钟），要求音视频精确同步
- ✅ 使用TTS生成配音，需要视频画面与语音对齐
- ✅ 分段开发视频内容（开场/正文/结尾），每段独立音频
- ✅ 已有图片、视频素材，需要组合成带配音的完整视频
- ✅ 制作系列视频（教程、游戏开发日志、产品介绍），需要可复用的项目模板
- ✅ 需要实时预览视频效果，边开发边调整

## 📋 协作流程（6个确认节点）

```
1. 需求讨论确认
   ↓
2. 脚本分段确认
   ↓
3. 音频配置确认
   ↓
4. 音频生成预览确认
   ↓
5. 每个Part预览确认
   ↓
6. 完整视频预览确认
   ↓
渲染输出 🎉
```

## 🎨 Antigravity编码规范

本技能严格遵循Antigravity的Remotion最佳实践：

1. ✅ **所有动画使用 `useCurrentFrame()` 驱动**
2. ✅ **使用 `staticFile()` 引用素材**
3. ✅ **使用 `interpolate()` 实现平滑过渡**
4. ✅ **使用 `<Sequence>` 控制时间轴**
5. ✅ **使用 `<Series>` 自动排列**
6. ✅ **样式全部内联**
7. ✅ **使用 `@remotion/google-fonts` 管理字体**

## 📁 项目结构

```
my-video-project/
├── src/
│   ├── FullVideo.tsx          # 主视频组件
│   ├── Part1-Welcome.tsx      # 分段组件1
│   ├── Part2-Content.tsx      # 分段组件2
│   ├── shared.tsx             # 共享组件
│   ├── audio-timings.json     # ⭐ 音频时长数据中枢
│   └── index.tsx              # Remotion入口
├── public/
│   ├── part1.mp3              # TTS音频1
│   ├── part2.mp3              # TTS音频2
│   └── (assets...)            # 图片/视频素材
└── scripts/
    ├── generate_audio.py      # Edge TTS音频生成
    └── generate_audio_timings.py # ⭐ 提取音频时长
```

## 💡 使用示例

### 示例1: 制作游戏开发日志

**用户**: "帮我制作一个游戏开发日志视频"

**执行流程**:
1. 🤝 讨论需求、脚本、风格
2. 🤝 确认脚本分段
3. 🤝 确认音频配置
4. 🔊 生成TTS音频
5. 🤝 用户预览确认
6. 📊 生成audio-timings.json
7. 🎬 编写视频组件（每个Part后预览）
8. 🎯 完整视频预览确认
9. 📤 渲染输出

### 示例2: 修改视频

**用户**: "Part2图片超出屏幕了，音频语速太快了"

**执行流程**:
1. 📍 定位问题
2. 🔧 调整图片尺寸
3. 🔊 重新生成音频
4. 📊 更新audio-timings.json
5. 🎯 预览确认
6. 📤 重新渲染

## ⚠️ 常见问题

| 问题 | 解决方案 |
|------|----------|
| `ERR_ABORTED` 音频加载失败 | 已知预览问题，不影响渲染输出 |
| 找不到 `audio-timings.json` | 启用 `resolveJsonModule` |
| 图片超出屏幕 | 使用 `objectFit: 'contain'` + `maxHeight` |
| 中文乱码 | 避免使用PowerShell replace，直接用Write工具 |

## 📚 相关链接

- [Remotion官方文档](https://www.remotion.dev/docs/)
- [Edge TTS](https://github.com/rany2/edge-tts)
- [Trae技能文档](https://docs.trae.ai/skills)
- [arxiv-claude-skills](https://github.com/arxiv-claude-skills)

## 🤝 贡献

欢迎提交Issue和Pull Request！

## 📄 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

---

**记住：先讨论、再确认、后生成、可修改！** 🎯

**Remember: Discuss first, confirm next, generate last, modify anytime!**
