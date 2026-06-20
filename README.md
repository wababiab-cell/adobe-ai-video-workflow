# Adobe AI Video Workflow

This repository stores the planning files, prompts, subtitles, and automation notes for an Adobe-based AI video workflow.

## Workflow

1. Write the video idea and storyboard in `storyboard/episode-001.md`.
2. Generate AI video shots with Adobe Firefly using `prompts/firefly-prompts.md`.
3. Edit the downloaded shots in Adobe Premiere Pro.
4. Add motion graphics in Adobe After Effects when needed.
5. Clean narration and music in Adobe Audition.
6. Export platform versions through Adobe Media Encoder.
7. Keep prompts, subtitles, and project notes versioned in GitHub.

## Recommended Folder Usage

- `prompts/`: Firefly prompts and AI generation notes.
- `storyboard/`: episode scripts, shot lists, narration, and timing.
- `subtitles/`: `.srt` subtitle files.
- `scripts/`: editing plans and automation notes.
- `assets-notes/`: lists of local/cloud assets without uploading large media files.
- `outputs/`: exported videos. This folder is ignored by Git.

## Important Rules

- Do not commit API keys, passwords, or `.env` files.
- Do not commit large video files unless you intentionally use Git LFS.
- Keep Adobe project files local unless the team needs them in version control.
- Store final exports in local storage, cloud drive, or release packages instead of normal Git history.

## First Practice Project

Create a 30-second vertical coffee commercial:

- Format: 9:16 vertical short video
- Length: 30 seconds
- Shots: 6
- Tools: Adobe Firefly, Premiere Pro, Codex, GitHub
- Output: one MP4 for Douyin, Xiaohongshu, TikTok, or Reels
