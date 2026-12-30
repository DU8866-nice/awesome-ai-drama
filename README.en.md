# Awesome AI Drama

[![Stars](https://img.shields.io/github/stars/DU8866-nice/awesome-ai-drama?style=flat-square)](https://github.com/DU8866-nice/awesome-ai-drama) [![Last commit](https://img.shields.io/github/last-commit/DU8866-nice/awesome-ai-drama?style=flat-square)](https://github.com/DU8866-nice/awesome-ai-drama/commits) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey?style=flat-square)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

[简体中文](README.md) | **English**

A curated list of open-source tools for making AI short dramas and AI motion comics (manju), from script and storyboard to consistent characters, video generation, voice, lip sync, editing and release. Every entry shows its stars and last update, refreshed and re-ranked weekly.

## Why this list

AI dramas now make up most of China's micro-drama output: an [article on The Paper's creator platform](https://www.thepaper.cn/newsDetail_forward_33483129), citing the China Netcasting Services Association, says that about 122,000 of the roughly 128,000 micro-dramas released in Q1 2026 were AI-made. Open-source projects in this space are multiplying but scattered. This list keeps the ones that work and are still maintained, ordered by production stage, plus the Chinese rules you need to know before publishing.

## Production pipeline

```mermaid
flowchart TB
  subgraph P1 [Pre-production]
    direction LR
    A[Script / adaptation] --> B[Storyboard] --> C[Character & scene assets] --> D[Image-to-video]
  end
  subgraph P2 [Post-production]
    direction LR
    E[Voice & lip sync] --> F[Music & SFX] --> G[Edit · subtitles · upscale] --> H[Label, file, publish]
  end
  P1 --> P2
```

## Quick start: pick a route

| Route | For | Suggested stack |
|---|---|---|
| No code | Fastest results | [Jimeng](https://jimeng.jianying.com/) or [Kling](https://kling.ai/) for shots + [IndexTTS](https://github.com/index-tts/index-tts) for voice + [VideoCaptioner](https://github.com/WEIFENG2333/VideoCaptioner) for subtitles |
| All-in-one open studio | A full workspace you can self-host | [Toonflow](https://github.com/HBAI-Ltd/Toonflow-app) or [LocalMiniDrama](https://github.com/xuanyustudio/LocalMiniDrama) with your own model keys |
| Fully local | You have a GPU and want control | [ComfyUI](https://github.com/Comfy-Org/ComfyUI) + [Wan2.2](https://github.com/Wan-Video/Wan2.2) + [Qwen-Image](https://github.com/QwenLM/Qwen-Image) for character sheets + [GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) + [InfiniteTalk](https://github.com/MeiGen-AI/InfiniteTalk) for lip sync |
| Agent workflow | Claude Code or Codex writes scripts and shots | [shuohao-skills](https://github.com/eternityspring/shuohao-skills) or [drama-skills](https://github.com/zenstory-ai/drama-skills), then any video model |

## Contents

- [Quick start: pick a route](#quick-start-pick-a-route)
- [All-in-one drama studios](#all-in-one-drama-studios)
- [Agent skills (script, storyboard, prompts)](#agent-skills-script-storyboard-prompts)
- [Open video generation models](#open-video-generation-models)
- [Character consistency and image generation](#character-consistency-and-image-generation)
- [Voice, TTS and voice cloning](#voice-tts-and-voice-cloning)
- [Lip sync and talking video](#lip-sync-and-talking-video)
- [Music and sound effects](#music-and-sound-effects)
- [Editing, subtitles and post-production](#editing-subtitles-and-post-production)
- [Narration, novel promos and short video](#narration-novel-promos-and-short-video)
- [ComfyUI ecosystem](#comfyui-ecosystem)
- [Prompt and case libraries](#prompt-and-case-libraries)
- [Commercial models and platforms (not open source)](#commercial-models-and-platforms-not-open-source)
- [Rules for publishing in mainland China](#rules-for-publishing-in-mainland-china)
- [Related lists](#related-lists)
- [Contributing](#contributing)

Legend: 🆕 created in the last 90 days　💤 no update for over a year　⭐ stars (as of 2026-12-30)

## All-in-one drama studios

Open-source workspaces that take a novel or a one-line idea through script, character assets, storyboard, image and video generation to a finished cut. Most can be self-hosted with your own model keys.

| Project | Description | ⭐ | Last update |
|---|---|---:|---|
| [Toonflow-app](https://github.com/HBAI-Ltd/Toonflow-app) | Drama and motion-comic studio with an infinite canvas, AI agents and visual workflows covering script, storyboard, assets and image/video generation; self-hostable with MCP and plugins. | 25.8k | 2026-12 |
| [huobao-drama](https://github.com/chatfire-AI/huobao-drama) | Huobao Drama, an end-to-end generator that turns one sentence into a finished short drama. | 18.7k | 2026-12 |
| [ArcReel](https://github.com/ArcReel/ArcReel) | Self-hosted, agent-driven workspace that turns novels and scripts into assets, storyboards, videos and CapCut drafts, with cross-shot consistency and cost tracking. | 7.9k | 2026-12 |
| [Jellyfish](https://github.com/Forget-C/Jellyfish) | End-to-end production workspace for AI short dramas, from script and structured storyboards to consistency management, generation and export. | 7.8k | 2026-12 |
| [printfilm](https://github.com/yi1108/printfilm) | Platform for AI short-video marketing and AI short-drama creation. | 7.0k | 2026-12 |
| [dramaclaw](https://github.com/dramaclaw/dramaclaw) | General-purpose AIGC video engine with one pipeline from script to film, for dramas, ads and product videos. | 5.2k | 2026-12 |
| [moyin-creator](https://github.com/MemeCalculate/moyin-creator) | Desktop app for AI film and short-drama production: script parsing, character bibles with reference images, storyboards with camera settings and batch image/video generation, with Seedance 2.5 support. | 4.9k | 2026-12 |
| [opentv](https://github.com/nexu-io/opentv) 🆕 | Local-first desktop studio for short dramas and motion comics (macOS, Windows, Linux) with 200+ remixable templates where you swap cast, art style, voices and language; Codex, Claude Code and other agents drive script breakdown, the canvas, keyframes, video, lip sync and FFmpeg mastering over MCP; bring your own model keys. | 2.9k | 2026-12 |
| [LocalMiniDrama](https://github.com/xuanyustudio/LocalMiniDrama) | Local-first AI drama maker, story to storyboard to video with data kept on your machine; supports Seedance 2. | 2.8k | 2026-12 |
| [BigBanana-AI-Director](https://github.com/shuyu-labs/BigBanana-AI-Director) | AI drama director platform built on a Script-to-Asset-to-Keyframe workflow for consistent characters, scenes and camera moves. | 2.5k | 2026-12 |
| [open-ai-canvas](https://github.com/ddcat-ai/open-ai-canvas) | Yingce, an infinite-canvas workspace for AI film and drama with scripts, characters, structured storyboards, 3D previs, multimodal generation, an asset library and timeline editing. | 2.4k | 2026-12 |
| [ai_story](https://github.com/xhongc/ai_story) | Automated generator for AI videos, anime clips and AI dramas. | 2.3k | 2026-12 |
| [aid-studio](https://github.com/shijue-aid/aid-studio) | Self-hostable studio for AI dramas, films and comics with script, assets, storyboards, generation, dubbing and preview. | 2.2k | 2026-12 |
| [AIComicBuilder](https://github.com/LingyiChen-AI/AIComicBuilder) | Turns scripts into animated comic videos with AI character design, storyboarding and video synthesis. | 2.0k | 2026-04 |
| [ai-fusion-video](https://github.com/Stonewuu/ai-fusion-video) | Agent-based end-to-end platform for short dramas, motion comics and videos, built with Java and AgentScope. | 1.9k | 2026-12 |
| [CozyClay](https://github.com/HaD0Yun/CozyClay) | Open-source 3D previs studio in the browser: block a set, move characters and set camera moves and cuts (or let an agent build the scene from a description), then export a reference video with per-shot prompts or a depth pass of the timeline for AI video models; starts with one npx command. | 1.8k | 2026-12 |
| [LingGuo-Drama](https://github.com/LingGuoAI/LingGuo-Drama) | Lingguo Drama, a one-stop generator for mini-dramas and motion comics. | 1.7k | 2026-08 |
| [ai-moive-studio](https://github.com/869413421/ai-moive-studio) | AICON, an infinite-canvas AI video workspace where a natural-language assistant wires text, image and video nodes; it breaks novels and scripts into characters, storyboards and keyframes for video generation and can build narrated chapter videos; self-hosted with Docker and your own model providers. | 1.7k | 2026-12 |
| [lumenx](https://github.com/alibaba/lumenx) | LumenX Studio from Alibaba, turning novel text into motion video through script analysis, character design, storyboarding and synthesis. | 1.6k | 2026-12 |
| [novanova-studio](https://github.com/Swayingleaves/novanova-studio) | Agent-driven platform with image and video generation, infinite canvas, novel-to-drama and a 3D director stage. | 1.3k | 2026-12 |
| [reveric](https://github.com/looplj/reveric) 🆕 | Reveric, an agent-driven desktop workspace combining novel and screenplay editors, a storyboard canvas, a 3D director stage and a multi-track editor, using your own model keys. | 1.3k | 2026-12 |
| [StoryGen-Atelier](https://github.com/0xsline/StoryGen-Atelier) | Storyboard and video tool using Gemini for boards and frames, Veo for transition clips and ffmpeg for the final cut. | 1.1k | 2026-12 |
| [TypeTale](https://github.com/TypeTale/TypeTale) | TypeTale, a free AIGC video app for AI dramas, films and novel-promo videos. | 952 | 2026-12 |
| [wind-comic](https://github.com/ChrisChen667788/wind-comic) | Self-hosted AI film studio that turns dialogue into a shot list, lets you rehearse blocking and lenses on a 3D stage, retake a single shot while keeping characters consistent, and cut a subtitled film; bring your own models. | 788 | 2026-12 |
| [TapCanvas](https://github.com/anymouschina/TapCanvas) | Agent-driven infinite canvas for AI film and motion comics that keeps script, characters and scenes, storyboards, clips and the final cut on one canvas; includes a one-click film mode and Docker self-hosting with your own model keys. | 767 | 2026-12 |
| [Nomi](https://github.com/aqm857886159/Nomi) | Local-first AI video workbench; bring any model or local ComfyUI and let Claude Code or Codex direct it over MCP into an editable first cut. | 729 | 2026-12 |
| [Open-AI-Micro-Drama-Generator](https://github.com/Anil-matcha/Open-AI-Micro-Drama-Generator) | Multi-agent micro-drama generator, screenwriter to storyboard to frames to video. | 636 | 2026-11 |
| [director-desk](https://github.com/mangfufu/director-desk) | 3D previs tool for AI short dramas: block out sets and actor movement with grey-box assets, design multi-camera paths, dolly zooms and handheld shake, and batch-export reference videos with per-scene video prompts; a built-in assistant or an MCP agent can edit the project. | 612 | 2026-12 |
| [CineGen-ShortDrama](https://github.com/UllrAI/CineGen-ShortDrama) | AI director system for manga dramas, anime, short dramas and motion comics. | 606 | 2026-09 |
| [AI-Canvas-tauri](https://github.com/Tenney95/AI-Canvas-tauri) | Free, lightweight AI canvas for drama scripts, characters, storyboards, generation and editing, with ComfyUI, agents and MCP. | 522 | 2026-12 |
| [novelvids](https://github.com/Anning01/novelvids) | Self-hostable AI drama workspace covering story, character assets, storyboards and generation. | 441 | 2026-12 |
| [KomaSlate](https://github.com/xeronsh/KomaSlate) | Local AI short-film studio built on DeepSeek Harness: script breakdown, character anchors, first frames, video and per-shot fixes are all versioned so you can lock shots, compare takes A/B and roll back, with FFmpeg grading, transitions and vertical reframing and export to MP4, CapCut drafts or FCPXML. | 419 | 2026-12 |
| [Kinema](https://github.com/chillzhuang/Kinema) | Video agent driven by Codex or Claude Code that plans chapters and shots and manages assets through to the final film. | 243 | 2026-11 |

## Agent skills (script, storyboard, prompts)

Skill packs for Claude Code, Codex, DeepSeek Harness and similar agents, for people who already have generation tools and want the agent to write scripts and shot lists.

| Project | Description | ⭐ | Last update |
|---|---|---:|---|
| [seedance-2.0](https://github.com/Emily2040/seedance-2.0) | Full production pipeline for filmmaking with Seedance 2.0. | 8.8k | 2026-10 |
| [shuohao-skills](https://github.com/eternityspring/shuohao-skills) | Short-drama skills for character bibles, adaptation outlines, art bibles, screenplays and storyboards. | 8.1k | 2026-12 |
| [drama-skills](https://github.com/zenstory-ai/drama-skills) | Novel-to-script, character turnarounds, shot lists, generation prompts and final-cut review. | 6.5k | 2026-12 |
| [seedance2-skill](https://github.com/dexhunter/seedance2-skill) | Skill for writing strong Seedance 2.0 video prompts. | 4.7k | 2026-09 |
| [manju-laoli-skill](https://github.com/lixiaoxiao9888-create/manju-laoli-skill) | Manga-drama suite where one director skill coordinates sub-skills for style, script, assets, shots, prompts and QA. | 4.3k | 2026-12 |
| [Seedance2-Storyboard-Generator](https://github.com/liangdabiao/Seedance2-Storyboard-Generator) | Turns novels and stories into multi-episode scripts and storyboards designed for Seedance 2.0. | 3.2k | 2026-12 |
| [seedance-prompt-skill](https://github.com/songguoxs/seedance-prompt-skill) | Skill that writes Seedance 2.0 video prompts. | 3.1k | 2026-02 |
| [short-drama](https://github.com/0xsline/short-drama) | Short-drama screenwriting skill from concept and episodes to self-review, compliance and overseas release. | 1.8k | 2026-04 |
| [ai-manju-skills](https://github.com/zhanghao123vip/ai-manju-skills) 🆕 | AI manga-drama skills across 21 genres, from one idea to plan, asset prompts, episodes, shots and video prompts. | 1.2k | 2026-11 |
| [oh-story-dsh](https://github.com/zenstory-ai/oh-story-dsh) | DeepSeek Harness plugin whose drama workbench keeps per-episode script, visual bible, shot list and image/video prompts, arranges references, keyframes and clips on an infinite canvas, and with your keys calls Seedance, MiniMax H3 and other APIs to generate and assemble the cut; also has novel, novel-to-game and video-recap workbenches. | 968 | 2026-12 |
| [short-drama-factory](https://github.com/lixiaoxiao9888-create/short-drama-factory) | Industrial short-drama screenwriting system that turns an idea or web novel into a 60 to 100 episode script. | 882 | 2026-12 |
| [DirectorSKILL](https://github.com/wuwangzhang1216/DirectorSKILL) | Director agent skill that expands a script, a passage of prose or a single keyframe into a production plan with beats, blocking, a shot list, keyframe and image-to-video prompts, a sound plan, an edit timeline, a continuity bible and a QC loop keyed to failure types, with 44 optional director-style overlays. | 590 | 2026-12 |
| [screen-creative-skills](https://github.com/VanGong1999/screen-creative-skills) | 31 film and TV development skills for IP adaptation, premise, character bios, breakdowns and outlines. | 569 | 2026-12 |
| [OnlyShot](https://github.com/A-cat-with-carrots/OnlyShot) | Five-step short-drama pipeline (script, shots, frames, video, edit) integrated with Jimeng and Seedance. | 475 | 2026-11 |
| [Micro-Drama-Skills](https://github.com/zhaihao118/Micro-Drama-Skills) | Claude Skills that automate a micro-drama workflow from script and characters to storyboards and video jobs. | 359 | 2026-02 |
| [story-shot-agent](https://github.com/neopen/story-shot-agent) | Agent that splits any script into shots and writes consistent text-to-video prompts across them. | 261 | 2026-12 |
| [Wan-skills](https://github.com/Wan-Video/Wan-skills) | Official Wan agent skills for calling Wan generation from your agent. | 88 | 2026-04 |

## Open video generation models

Video models with downloadable weights for local runs or ComfyUI. Without enough VRAM, start with their hosted APIs or a cloud ComfyUI.

| Project | Description | ⭐ | Last update |
|---|---|---:|---|
| [Open-Sora](https://github.com/hpcaitech/Open-Sora) | Open-Sora, efficient open video generation for everyone. | 30.0k | 2026-04 |
| [Wan2.2](https://github.com/Wan-Video/Wan2.2) | Wan2.2 from Alibaba, an open large-scale video model for text-to-video and image-to-video. | 21.5k | 2026-09 |
| [Wan2.1](https://github.com/Wan-Video/Wan2.1) | Wan2.1, the previous Wan generation, with many community workflows and LoRAs. | 17.9k | 2026-03 |
| [FramePack](https://github.com/lllyasviel/FramePack) 💤 | Makes long video diffusion practical on consumer GPUs. | 17.6k | 2025-10 |
| [MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3) | MiniMax's open-weight audio-video model for text, first/last-frame and reference-driven (image, video, audio) generation of 4-15 s clips with stereo sound. | 13.1k | 2026-10 |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | Tencent Hunyuan video generation framework. | 13.0k | 2026-10 |
| [LTX-Video](https://github.com/Lightricks/LTX-Video) | LTX-Video, a fast open video model. | 11.9k | 2026-12 |
| [LTX-2](https://github.com/Lightricks/LTX-2) | LTX-2 family audio-video models (LTX-2.5 recommended) with pipelines for dialogue re-dubbing (DubIt) and section retakes, plus a LoRA / IC-LoRA trainer. | 10.9k | 2026-11 |
| [Sana](https://github.com/NVlabs/Sana) | NVIDIA's SANA codebase, including SANA-Video 2.0 (5B, 720p text-to-video and text+image-to-video, with a 4-step preview) and SANA-Video 2.5 (16B, 5 to 15 s of 768p video with synchronized stereo audio from text); a 5 s clip with 2.5 needs about 46 GB of VRAM, and the few-step model follows the MiniMax H3 Community License. | 10.1k | 2026-12 |
| [SkyReels-V2](https://github.com/SkyworkAI/SkyReels-V2) | SkyReels-V2, an infinite-length film generation model. | 7.9k | 2026-01 |
| [HunyuanVideo-1.5](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5) | HunyuanVideo-1.5, a lightweight video model. | 4.7k | 2026-04 |
| [MAGI-1](https://github.com/SandAI-org/MAGI-1) | Autoregressive large-scale video generation that extends clip by clip. | 3.8k | 2026-06 |
| [tela](https://github.com/sfumato-ai/tela) 🆕 | Python-free C++ / CUDA engine that runs MiniMax H3 reference-to-video and first/last-frame video with audio plus H3-Image in a single binary, with image editing and upscalers, RTX 20 to 50 series support and low-VRAM weight streaming; BSL 1.1, free for individuals and teams under USD 1M in revenue. | 3.4k | 2026-12 |
| [h3-ncnn-vulkan](https://github.com/nihui/h3-ncnn-vulkan) 🆕 | ncnn port of MiniMax H3 as a standalone executable that runs on NVIDIA, AMD, Intel and Apple GPUs through Vulkan without CUDA, PyTorch or Python; supports text, first/last-frame and multi-reference generation with stereo audio, LoRAs and weight streaming. | 3.1k | 2026-12 |
| [Helios](https://github.com/PKU-YuanGroup/Helios) | Real-time long video generation model. | 2.3k | 2026-12 |
| [HunyuanVideo-I2V](https://github.com/Tencent-Hunyuan/HunyuanVideo-I2V) | Customizable image-to-video model based on HunyuanVideo. | 1.9k | 2026-04 |
| [MovieRoll](https://github.com/Tencent-Hunyuan/MovieRoll) 🆕 | Tencent Hunyuan's MovieRoll, a long-video framework built on HunyuanVideo-1.5 that renders up to about 60 seconds of 480p footage in one continuous shot from a single prompt or an ordered list of event prompts (T2V and I2V); full inference needs about 96 GB of VRAM, with no consumer-GPU or ComfyUI support yet. | 1.1k | 2026-12 |
| [MAGI-2](https://github.com/SandAI-org/MAGI-2) 🆕 | Sand.ai's open-weight MAGI-2 audio-video model (482B parameters, about 27B active per token) that generates picture and sound in one pass from text, a first frame or image, video and audio references at 540p or 720p; inference needs 8 GPUs with about 240 GB each. | 725 | 2026-12 |
| [SkyReels-V3](https://github.com/SkyworkAI/SkyReels-V3) | SkyReels V3 multimodal video generation model. | 622 | 2026-01 |
| [kandinsky-6](https://github.com/kandinskylab/kandinsky-6) 🆕 | Kandinsky 6.0 Video, open 3B and 29B models that generate 5-second clips with synchronized audio (including lip sync) from text or an image; works with Diffusers and ComfyUI. | 371 | 2026-12 |
| [hyperflow-h3-flash](https://github.com/Video-Rebirth/hyperflow-h3-flash) 🆕 | HyperFlow H3 Flash, a MiniMax H3 compressed to about 14B parameters that renders video with stereo audio in 4 to 8 steps from text, first/last frames or references; ships INT8 and GGUF weights (Q4 about 9 GB, runs on 24 GB GPUs) and ComfyUI nodes, under the MiniMax H3 Community License. | 282 | 2026-11 |

## Character consistency and image generation

Keeping a character on-model across shots is the hardest part of AI drama. Use these to make stable character sheets and keyframes before image-to-video.

| Project | Description | ⭐ | Last update |
|---|---|---:|---|
| [Qwen-Image](https://github.com/QwenLM/Qwen-Image) | Qwen-Image, strong at complex text rendering and precise editing, good for Chinese text in frame. | 8.6k | 2026-02 |
| [OmniGen2](https://github.com/VectorSpaceLab/OmniGen2) | Unified multimodal generation and editing model. | 4.1k | 2026-03 |
| [H3-Character-Sheet-Designer](https://github.com/ukr8b3g-cmyk/H3-Character-Sheet-Designer) 🆕 | ComfyUI node pack that uses MiniMax H3 reference inputs to turn one character image into a turnaround sheet with up to 13 views (head, full body, outfit front and back, hands and feet). | 755 | 2026-12 |
| [MiniMax-H3-Image](https://github.com/MiniMax-AI/MiniMax-H3-Image) 🆕 | MiniMax's open-weight image model for text-to-image and multi-image editing with up to 16 references in one checkpoint, producing roughly 16 MP images; ComfyUI workflows included. | 597 | 2026-11 |

## Voice, TTS and voice cloning

Character voices and narration. For multi-speaker dialogue, look at dialogue models such as MOSS-TTSD and VibeVoice.

| Project | Description | ⭐ | Last update |
|---|---|---:|---|
| [GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) | Few-shot voice cloning from about one minute of audio, widely used in Chinese communities. | 65.6k | 2026-11 |
| [VibeVoice](https://github.com/microsoft/VibeVoice) | Microsoft's open voice models for long-form, multi-speaker speech. | 58.0k | 2026-10 |
| [fish-speech](https://github.com/fishaudio/fish-speech) | Fish Speech open TTS with multilingual support. | 34.4k | 2026-12 |
| [index-tts](https://github.com/index-tts/index-tts) | IndexTTS from Bilibili, industrial-grade controllable zero-shot TTS. | 25.7k | 2026-09 |
| [CosyVoice](https://github.com/QwenAudio/CosyVoice) | CosyVoice multilingual voice generation with inference, training and deployment. | 25.1k | 2026-12 |
| [F5-TTS](https://github.com/SWivid/F5-TTS) | Zero-shot TTS based on flow matching. | 15.8k | 2026-12 |
| [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) | Qwen3-TTS with streaming synthesis, free-form voice design and voice cloning. | 15.6k | 2026-03 |
| [higgs-audio](https://github.com/boson-ai/higgs-audio) | Expressive text-audio foundation model from Boson AI. | 8.4k | 2026-12 |
| [MegaTTS3](https://github.com/bytedance/MegaTTS3) | ByteDance MegaTTS 3, zero-shot Chinese and English speech synthesis. | 6.1k | 2026-06 |
| [mimvox](https://github.com/tarpetos/mimvox) 🆕 | Local desktop app for voice cloning: train a voice from existing recordings or a guided reading (or clone zero-shot), then speak any text in 70 languages, make audiobooks or dub a video into another language; it can also design new voices. Free for personal use, paid licence for commercial work. | 2.8k | 2026-12 |
| [yovoice](https://github.com/leemysw/yovoice) | Offline audio studio for macOS, Windows and Linux built on audio.cpp: zero-shot voice cloning, voice design from a description and emotion control, story dubbing that assigns a character to each line of an imported script or subtitle file, plus transcription and ACE-Step / YuE2 song generation, with an MCP server; some model weights are non-commercial only. | 2.7k | 2026-12 |
| [FireRedTTS3](https://github.com/FireRedTeam/FireRedTTS3) | FireRedTTS3: zero-shot voice cloning in 24 languages and 21 Chinese dialects, plus voice design from text and speech editing in the Instruct model (the README limits cloning to academic research). | 1.7k | 2026-09 |
| [AuK](https://github.com/Tencent-Hunyuan/AuK) | Tencent Hunyuan's AuK speech model: zero-shot and instruction TTS plus editing recorded lines (replace, insert or delete words) and changing pace, pitch and emotion; includes ComfyUI nodes. | 1.7k | 2026-12 |
| [MOSS-TTSD](https://github.com/OpenMOSS/MOSS-TTSD) | Long-form multi-speaker dialogue synthesis with zero-shot cloning, good for character dialogue. | 1.4k | 2026-12 |
| [Ming-3.0-tts](https://github.com/inclusionAI/Ming-3.0-tts) 🆕 | Ming-3.0-tts speech models covering Chinese, English, Japanese, Korean and more plus Sichuanese and Cantonese, with voice cloning, voice design from text, emotion tags and multi-speaker dialogue in the tiny model. | 772 | 2026-11 |
| [ZONOS3-Mini](https://github.com/Zyphra/ZONOS3-Mini) 🆕 | Zyphra's ZONOS3-Mini multilingual TTS covering 43 languages including Mandarin, with zero-shot voice cloning and control over emotion, accent, pace and word emphasis; runs locally via PyTorch, MLX, ggml or in-browser WebGPU. | 539 | 2026-12 |

## Lip sync and talking video

Make characters deliver their lines. InfiniteTalk and MultiTalk handle long and multi-person dialogue; LivePortrait drives expressions.

| Project | Description | ⭐ | Last update |
|---|---|---:|---|
| [LivePortrait](https://github.com/KlingAIResearch/LivePortrait) | LivePortrait from the Kling team, animating portraits and driving expressions. | 20.0k | 2026-06 |
| [InfiniteTalk](https://github.com/MeiGen-AI/InfiniteTalk) | Unlimited-length talking video for image-to-video and video-to-video. | 8.6k | 2026-05 |
| [Sonic](https://github.com/jixiaozhong/Sonic) | Portrait animation driven by global audio perception. | 3.3k | 2026-12 |
| [MultiTalk](https://github.com/MeiGen-AI/MultiTalk) | Audio-driven multi-person conversational video generation. | 3.1k | 2026-05 |
| [Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) 🆕 | Shengshu's open Vidu S3 real-time video models: Avatar animates a portrait from driving audio with lip sync and body movement, and Editing changes appearance, props or surroundings in a video from text or reference images; ships inference code, a direction service and a browser client, streaming 1080p on several consumer GPUs. | 2.6k | 2026-12 |
| [fantasy-talking](https://github.com/Fantasy-AMAP/fantasy-talking) | Talking portrait generation with coherent motion. | 1.6k | 2026-12 |
| [echomimic_v3](https://github.com/antgroup/echomimic_v3) | Ant Group EchoMimic V3, 1.3B multimodal human animation. | 1.2k | 2026-03 |
| [ComplexSync](https://github.com/Playmate111/ComplexSync) | ComplexSync from Quwan (WACV 2027), a video lip-sync model that keeps the person's look in existing footage and regenerates the mouth for new audio in complex scenes; inference code with 12-step and 1-step checkpoints, the latter adding occlusion restoration and running about ten times faster. | 679 | 2026-12 |
| [X-Dub](https://github.com/KlingAIResearch/X-Dub) | X-Dub from the Kling team, mask-free visual dubbing that re-syncs a person's mouth in existing footage to new audio; single-person shots only for now. | 266 | 2026-08 |

## Music and sound effects

Score, theme songs and Foley. MMAudio and ThinkSound generate sound effects from the video itself.

| Project | Description | ⭐ | Last update |
|---|---|---:|---|
| [ACE-Step-1.5](https://github.com/ACE-Music/ACE-Step-1.5) | Local music generation model for Mac, AMD, Intel and CUDA. | 17.0k | 2026-12 |
| [YuE](https://github.com/multimodal-art-projection/YuE) | YuE and YuE2 full-song generation with zero-shot covers and music editing. | 14.2k | 2026-11 |
| [ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) 🆕 | ACE Music V1 Flash local song generation: up to 10 minutes of 48 kHz stereo songs in 30 languages or instrumentals from a description and optional lyrics, streamed while it renders on GPUs from 8 GB, with an editable score step, covers, stem splitting and MIDI transcription; Apache-2.0 code, community-licensed weights. | 8.4k | 2026-12 |
| [ace-step-ui](https://github.com/fspecii/ace-step-ui) | Desktop UI for ACE-Step 1.5, free local music generation. | 5.4k | 2026-06 |
| [heartlib](https://github.com/HeartMuLa/heartlib) | HeartMuLa open music generation model. | 3.9k | 2026-12 |
| [MMAudio](https://github.com/hkchengrex/MMAudio) | Video-to-audio synthesis. | 2.5k | 2026-02 |
| [ThinkSound](https://github.com/QwenAudio/ThinkSound) | ThinkSound, chain-of-thought audio generation from any modality, including video. | 1.4k | 2026-12 |

## Editing, subtitles and post-production

The last mile after generation: transcription, translation for overseas release, upscaling, frame interpolation and editing.

| Project | Description | ⭐ | Last update |
|---|---|---:|---|
| [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) 💤 | General image and video super-resolution (older but still widely used). | 38.5k | 2024-08 |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | Faster Whisper transcription, a building block for subtitles. | 28.0k | 2026-12 |
| [whisperX](https://github.com/m-bain/whisperX) | Speech recognition with word-level timestamps and diarization. | 27.3k | 2026-12 |
| [video2x](https://github.com/k4yt3x/video2x) | Machine-learning video upscaling and frame interpolation. | 23.3k | 2026-03 |
| [pyvideotrans](https://github.com/jianchang512/pyvideotrans) | Translates videos with dubbing and embedded subtitles, useful for overseas release. | 20.3k | 2026-12 |
| [VideoLingo](https://github.com/Huanshere/VideoLingo) | Netflix-grade subtitle splitting, translation, alignment and dubbing in one click. | 19.9k | 2026-12 |
| [Waifu2x-Extension-GUI](https://github.com/AaronFeng753/Waifu2x-Extension-GUI) | GUI for upscaling and interpolation with Real-ESRGAN, Real-CUGAN, RIFE and more; good for anime. | 17.4k | 2026-12 |
| [VideoCaptioner](https://github.com/WEIFENG2333/VideoCaptioner) | LLM-powered subtitle generation, segmentation, correction and translation. | 16.9k | 2026-12 |
| [shotcut](https://github.com/mltframework/shotcut) | Cross-platform open-source video editor. | 16.1k | 2026-12 |
| [SmartSub](https://github.com/buxuku/SmartSub) | Desktop app to transcribe, translate, dub and burn subtitles. | 6.5k | 2026-12 |
| [SeedVR](https://github.com/ByteDance-Seed/SeedVR) | ByteDance SeedVR and SeedVR2, diffusion-based video restoration and upscaling. | 1.5k | 2026-01 |
| [Practical-RIFE](https://github.com/hzwer/Practical-RIFE) | Practical frame interpolation for smoother motion. | 1.1k | 2026-12 |
| [CutVoke](https://github.com/frankShan001/CutVoke) | Local open-source video editor (preview) where agents such as Claude Code or Codex rough-cut and caption on a multi-track timeline over MCP or CLI, then you refine the edit in the same desktop app. | 81 | 2026-12 |

## Narration, novel promos and short video

For commentary videos, novel promos and highlight clips rather than full dramas.

| Project | Description | ⭐ | Last update |
|---|---|---:|---|
| [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Generates HD short videos from a topic or keyword. | 151.4k | 2026-12 |
| [NarratoAI](https://github.com/linyqh/NarratoAI) | One-click AI narration and editing, suited to film and drama recaps. | 12.3k | 2026-10 |
| [YouDub-Desktop](https://github.com/liuzhao1225/YouDub-Desktop) | Desktop app for video localization and dubbing (formerly YouDub-webui): transcription, subtitle translation, per-sentence voice cloning, vocal separation and mixing. | 6.1k | 2026-12 |
| [sielmi](https://github.com/Agions/sielmi) | sielmi, a multi-agent desktop studio for drama recaps, film commentary and highlight edits that exports CapCut drafts. | 480 | 2026-12 |
| [AI_novel](https://github.com/tyxben/AI_novel) | AI creative workshop that writes long novels with a multi-agent pipeline and turns chapters into 9:16 motion-comic videos with character references and multi-voice narration, plus audio dramas and idea-to-video shorts; web UI, CLI and MCP. | 282 | 2026-12 |

## ComfyUI ecosystem

The core of most local setups; nearly every open video, voice and lip-sync model has ComfyUI nodes.

| Project | Description | ⭐ | Last update |
|---|---|---:|---|
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | Node-based diffusion GUI and backend, the de facto standard for local AIGC. | 153.9k | 2026-12 |
| [ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper) | ComfyUI wrapper nodes for Wan and related video models. | 6.9k | 2026-11 |
| [FreeVideo](https://github.com/FlashML-org/FreeVideo) | Local MiniMax H3 runtime shipped as a ComfyUI plugin plus desktop installers; it picks precision and memory strategy per GPU and runs in about 8 GB of VRAM (NVIDIA RTX 30 series or newer; Mac build in preview). | 6.8k | 2026-12 |
| [ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo) | Official Lightricks ComfyUI nodes and workflows for LTX-2 / LTX-2.3 audio-video generation, with IC-LoRA controls (pose, depth, camera) and upscalers. | 4.4k | 2026-11 |
| [ComfyUI-VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) | Common video nodes for loading, combining and exporting. | 2.0k | 2026-12 |
| [ComfyUI-Frame-Interpolation](https://github.com/Fannovel16/ComfyUI-Frame-Interpolation) | Frame interpolation nodes for ComfyUI. | 1.1k | 2026-12 |
| [comfyui-AICG3D](https://github.com/JGRFW/comfyui-AICG3D) | Local short-drama workspace plugin for ComfyUI with long-video generation. | 893 | 2026-12 |
| [ComfyUI-H3-FaceRefine](https://github.com/Carasibana/ComfyUI-H3-FaceRefine) | ComfyUI nodes that track small faces in MiniMax H3 video frame by frame, crop and regenerate them with H3, then composite them back to fix faces in wide and distant shots. | 716 | 2026-12 |
| [ComfyUI-H3-Continuity-Studio](https://github.com/KadoBOT/ComfyUI-H3-Continuity-Studio) 🆕 | ComfyUI node pack that turns MiniMax H3 into a multi-shot timeline, carrying visual memory from earlier clips into later shots across scene and camera changes, with top-down scene maps, non-destructive editing, range-based regeneration, story-writing helpers and a node that limits colour drift over long chains. | 244 | 2026-12 |

## Prompt and case libraries

Copy what already works.

| Project | Description | ⭐ | Last update |
|---|---|---:|---|
| [rea-video](https://github.com/JuneYaooo/rea-video) 🆕 | Breaks any video down shot by shot, judging whether each shot was filmed, AI-generated or built in code, reverse-engineers prompts for AI shots and drafts a remake plan, with an HTML report and an agent-readable VIDEO.md; the README asks users to learn the structure rather than reuse others' footage. | 22.9k | 2026-12 |
| [awesome-image-video-prompts](https://github.com/ai-boost/awesome-image-video-prompts) | Copy-ready prompts for leading image and video models, with real outputs and sources. | 3.8k | 2026-12 |
| [LearnPrompt/awesome-seedance](https://github.com/LearnPrompt/awesome-seedance) | Source-traced Seedance prompt library with cross-model retests and templates in three languages. | 3.0k | 2026-12 |
| [ZeroLu/awesome-seedance](https://github.com/ZeroLu/awesome-seedance) | High-fidelity Seedance 2.0 prompts and resources for film, anime and ads. | 3.0k | 2026-12 |
| [rea-toon](https://github.com/JuneYaooo/rea-toon) 🆕 | Short-drama breakdown tool from the rea-video author: an agent watches a motion-comic, live-action or AI drama shot by shot to explain why it works and recover the script and shot script, writing HTML pages for you and a VIDEO.md for agents; needs a vision-capable agent or model, non-commercial licence. | 425 | 2026-12 |

## Commercial models and platforms (not open source)

The fastest way to get footage without a local setup. Features and pricing change often, so check each site.

| Platform | Description |
|---|---|
| [Jimeng AI (ByteDance)](https://jimeng.jianying.com/) | ByteDance's creation platform with the Seedream image and Seedance video models. |
| [Kling AI (Kuaishou)](https://kling.ai/) | Kuaishou's video generation platform. |
| [Hailuo AI (MiniMax)](https://hailuoai.com/) | MiniMax's creation app centred on video generation. |
| [Vidu (Shengshu)](https://www.vidu.cn/) | Shengshu's platform for reference-, text- and image-to-video. |
| [Wan via Alibaba Cloud Model Studio](https://help.aliyun.com/zh/model-studio/video-generate-edit-model/) | Official API for Alibaba's Wan video models, including reference-to-video, editing and avatars. |
| [PixVerse](https://pixverse.ai/) | AISHI Technology's video generation platform. |
| [RunningHub](https://www.runninghub.ai/) | Cloud ComfyUI for running open video workflows without a local GPU, with an API. |
| [MartLLM](https://martllm.com/docs/mcp) | Hosted API and MCP server aggregating 340+ image, video, music, speech and text models (including Kling, Seedance and Hailuo), for batch shot-by-shot stills and clips, dubbing and score; it quotes each call first and can cap the cost, media links expire so files must be downloaded, and there is no free tier. |

## Rules for publishing in mainland China

> A plain summary of public rules for orientation only, not legal advice. Check the original text and platform rules.

- **[Measures for Labeling AI-Generated Synthetic Content](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm)**: Issued by the CAC and three other authorities, in force since 1 September 2025. AI-generated video and audio need visible labels and metadata labels, which must not be removed or altered.
- **[Micro-Drama Development Management Measures (NRTA Order No. 16)](https://www.news.cn/legal/20260731/4b8eea40226644d0a347c72ea1b21b75/c.html)**: In force since 1 September 2026; micro-dramas are split into three classes by budget and subject, each with filing and distribution licensing.
- **[Notice on tiers for AI micro-dramas](https://m.163.com/dy/article/L0B868QC053469RG.html)**: Published by the NRTA on 25 June 2026 and effective 1 July 2026; AI micro-dramas are tiered by budget (800k CNY and above or special subjects, 300k to 800k, under 300k). Link is a CCTV News report.

## Related lists

| Project | Description | ⭐ | Last update |
|---|---|---:|---|
| [awesome-short-drama-skills](https://github.com/UnderleveledBuilder/awesome-short-drama-skills) 🆕 | Curated AI drama agent skills. | 3.8k | 2026-12 |
| [awesome-ai-media-cn](https://github.com/JuneYaooo/awesome-ai-media-cn) | AI video production and social media tools. | 506 | 2026-12 |
| [awesome-ai-video](https://github.com/zhaotoday/awesome-ai-video) | Index of AI video production resources. | 98 | 2026-12 |

## Contributing

Suggestions and fixes are welcome: [open an issue](https://github.com/DU8866-nice/awesome-ai-drama/issues/new/choose) or edit [`data/tools.yaml`](data/tools.yaml) and send a PR. See [CONTRIBUTING.md](CONTRIBUTING.md). The README is generated, please do not edit it by hand.

## Star history

[![Star History Chart](https://api.star-history.com/svg?repos=DU8866-nice/awesome-ai-drama&type=Date)](https://star-history.com/#DU8866-nice/awesome-ai-drama&Date)

## License

[CC0 1.0](LICENSE). Each listed project keeps its own license.
