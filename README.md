# Video Storyboard Saver Skill 🎬✨

**Save AI video generation quota and tokens by previewing a keyframe every 4 seconds and passing those exact approved frames as direct visual references.**

## Why Use This Skill?

Generating AI videos blindly wastes limited video credits whenever a character drifts, a scene looks off, or on-screen text is misspelled. Static images are fast and inexpensive to generate and edit. This skill puts a visual 4-second storyboard approval gate in front of video generation so every video matches your vision on the first try.

## How It Works

1. **Plan 4-Second Visual Beats:** Breaks your video duration into 4-second keyframes (`0s`, `4s`, `8s`, `12s`, `16s`, ...) with a cleanly paced voiceover script.
2. **Preview & Edit Cheaply First:** Generates one static preview image per 4-second beat in your target aspect ratio (`9:16`, `16:9`, etc.). You can refine or regenerate any single frame without touching your video quota.
3. **Direct Visual Reference:** Once you approve the storyboard, the exact approved keyframes are passed directly as `image_references` into video generation, keeping characters, lighting, and scenes consistent from start to finish.

## How to Use

1. Download or copy `SKILL.md` from this repository.
2. Import it into your AI assistant's Skills Manager (Gemini Skills / Agent Skills) or paste its instructions into your custom workflow.
3. Ask your assistant to create any video (Reel, Short, TikTok, ad, or story) and it will automatically preview 4-second keyframes before generating the video.
