 ---
name: video-storyboard-saver
description: Preview any AI video with keyframe screenshots every 4 seconds and use those exact approved frames as visual references during video generation to save video quota and tokens. Use whenever the user asks to generate, script, storyboard, or create an AI video, Reel, TikTok, Short, or ad.
---
# Video Storyboard Saver

Save video generation quota and tokens by turning every AI video request into a visual 4-second keyframe storyboard first. Once the user approves every frame, pass those exact approved images directly as visual references (`image_references`) to the video model so the generated video faithfully matches the previewed frames on the first try.

## When to Use

- The user asks to generate an AI video, Reel, Story, TikTok, Short, or commercial.
- The user wants consistent characters, scenes, lighting, or on-screen text across a video without wasting video generation credits on blind retries.

## Core Principle

Generating or editing static images is cheap and fast compared to generating video. By previewing one keyframe every 4 seconds and fixing any visual or text errors in the image stage, the user sees the full visual flow of the video before spending a single video credit, and the approved frames lock in visual consistency when passed as references to the video model.

## Steps

1. **Plan the Script and 4-Second Beats**
   Break the requested video duration into 4-second visual beats (for example: 0s, 4s, 8s, 12s for a 16-second video, or 0s, 4s, 8s, 12s, 16s for a 20-second video). Write a concise scene table and a well-paced voiceover script that fits comfortably inside the duration with zero rushed endings or audio cutoff.

2. **Generate Keyframe Previews (Every 4 Seconds)**
   Before calling any video generation tool, generate one static preview image per 4-second beat in the target aspect ratio (e.g., 9:16 for Reels/Shorts, 16:9 for YouTube). Maintain strict visual consistency across all frames by referencing the same character, setting, and style.

3. **Inspect and Fix Before Showing**
   Review every generated keyframe for visual artifacts, character drift, or misspelled on-screen text. Fix any flawed frame immediately with an image edit before presenting the storyboard.

4. **Approval Gate (Zero Video Credits Spent Yet)**
   Present the script and all 4-second keyframe screenshots to the user and ask for confirmation or edits. If the user dislikes any specific frame (e.g., frame 3 or frame 4), regenerate or edit ONLY that frame until the user explicitly approves the full sequence.

5. **Generate the Video Using the Approved Frames as Direct References**
   Once the user approves the storyboard, call the video generation tool and pass the exact approved 4-second keyframe images directly as `image_references` for each corresponding segment. For videos longer than a single generation clip, extend seamlessly using the generated clip as a video reference alongside the remaining approved keyframe images so the entire video matches the approved storyboard from start to finish.

## Gotchas

- **Never skip the 4-second preview gate:** Do not invoke video generation until the user approves the storyboard images, unless the user explicitly asks to skip previews.
- **Never pass unapproved frames:** Only pass the final user-approved keyframe filenames as `image_references` to video generation.
- **Keep spoken lines unhurried:** Leave roughly one full second of breathing room at the end of each clip so voiceovers finish cleanly without audio distortion or cutoff.
- **Avoid garbled on-screen text:** Keep text inside frames minimal and verify exact spelling during the image stage before animating.
