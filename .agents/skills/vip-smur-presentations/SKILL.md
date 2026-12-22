---
name: vip-smur-presentations
description: Prepare VIP-SMUR final presentations from a semester recording, adapt SustainLab Figma thumbnails, save YouTube Studio drafts and stage project-page links in MkDocs.
---

# VIP-SMUR final presentations

## Identify the projects

Confirm the term and source recording. Read the semester section of mkdocs.yml on the current wiki branch. Match each slide title, spoken team name and repository to the actual page URL. The wiki may import README.md from separate project repositories. Do not assume the slug matches the title. Use Fa26 for a Fall 2026 video title, 26Fa on its artwork, and the configured lowercase URL for its page.

## Cut the recording

1. Inspect the source streams with ffprobe. Sample the slides across the meeting and transcribe speech locally when possible. Keep raw recordings, transcripts and working media out of Git.
2. Mark one interval list per project. Check the audio on both sides of every boundary. Keep short project-specific instructor introductions, student handoffs, prerecorded student contributions and demos. Remove agenda announcements, setup, false starts, Q&A, feedback and closing discussion. Check for interruptions within each talk. When a team restarts after a technical failure, use the complete take.
3. Cut in pauses. Re-encode at accurate boundaries and concatenate matching audio and video segments together. Preserve slide readability and sync. Prefer H.264 with yuv420p, AAC and faststart in MP4. Verify duration and streams, listen across every join and check opening and closing frames. Flag any demo the meeting failed to capture.

## Adapt the artwork

In [SustainLab Identity](https://www.figma.com/design/XscSkpPjg53NuW0lqjKWdJ/SustainLab_Identity?node-id=0-1), duplicate a prior project frame into free space below the last semester. Verify the duplicate's position before editing. Replace the semester and project text, retaining the typography, pattern and lab footer. Name the inner artwork after the project repository and export that layer at 2× PNG. Exclude the outer white slide. Fit to 16:9 by removing only excess pattern and shadow. Inspect each output at thumbnail size.

## Stage uploads and wiki changes

- Obtain authorization for the upload destination and wiki changes. Check [Studio](https://studio.youtube.com/channel/UCLg1CPpL-YB21BPwBrYIo8Q/videos/upload) for existing drafts before uploading or retrying. Match the channel and project, then upload only the reviewed cut.
- Follow the latest channel format. Use “VIP-SMUR — Fa26 — Project” with the current term and project. Include the full semester, project name, canonical wiki URL and the standard lab description. Verify the custom thumbnail and record the actual YouTube ID beside the source intervals.
- For drafts, use Save and close on Details. Check the channel list for Draft or Edit draft and review pending processing again. Never publish, schedule, change visibility or merge without separate explicit instructions.
- Check for an existing presentation link on each imported page and in the wiki overrides. Follow the current wiki convention. If the imported sources cannot be edited, scope a central template to the exact project pages. Test all relevant pages plus an unrelated page. Use a draft PR against the wiki development branch. Keep links off the live site until release.
- Report the Studio links, durations, processing issues, Figma location and draft PR. Before a later authorized release, check playback and thumbnail availability, then verify the resulting wiki links.
