---
name: videocut
description: Use the installed videocut CLI to cut local video files at hh:mm:ss boundaries with default keyframe-aligned stream copy or explicit --encode mode, while automatically discovering, trimming, and rebasing same-name SRT, VTT, ASS, or SSA sidecar subtitles. Use when Codex needs to extract a video segment, keep external subtitles synchronized, preview the FFmpeg plan, or handle a keyframe alignment error.
---

# VideoCut

Use the installed `videocut` command from any working directory. Do not reimplement
video or subtitle trimming in an ad hoc script when this CLI covers the job.

## Workflow

1. Verify the command exists:

```bash
command -v videocut
```

No auth or config is required. The command depends on `ffmpeg` and `ffprobe` on
`PATH` and reports a clear error if either is missing.

2. Preview the write with strict whole-second `hh:mm:ss` values:

```bash
videocut /path/to/video.mp4 -b 00:01:30 -e 00:03:00 --dry-run --json
```

Omit `-b/--start` to begin at `00:00:00`. Omit `-e/--end` to continue to the
video end. Use `-s/--subtitle /path/to/file.srt` to override automatic subtitle
discovery.

The default mode uses stream copy and aligns outward: start at the previous
keyframe and end at the next keyframe. It aborts before writing if either
boundary differs from the requested time by more than five seconds. Only add
`--encode` when the default command reports this alignment error or the user
explicitly requests re-encoding.

When no subtitle is specified, automatic discovery checks for an exact
same-stem file beside the video in this order: `.srt`, `.vtt`, `.ass`, `.ssa`.
If none exists, `videocut` cuts only the video.

3. Run the same command without `--dry-run` after checking the resolved output
paths and FFmpeg argv. Prefer default non-destructive output names or explicit
`-o/--out` video paths. The subtitle is always written beside the output video
with the same stem and its original subtitle extension.

When `-o/--out` is omitted, expect the output name to contain the actual aligned
begin and end timestamps. Each component uses `hh.mm.ss` or `hh.mm.ss.SSS`, for
example `movie.cut-00.59.58.023-01.06.04.mp4`. When no end is requested, use the
input video EOF timestamp for the end component.

## Safety

- Do not add `--overwrite` unless the user explicitly wants existing outputs replaced.
- Do not silently select a broader time range when parsing fails; require `hh:mm:ss`.
- Do not bypass a keyframe alignment error; rerun with `--encode` after reporting why.
- Interpret subtitle timestamps relative to the actual aligned start shown by `--dry-run`, not only the requested start.

## Examples

Cut from the beginning through ten minutes and use an automatically discovered subtitle:

```bash
videocut ./movie.mp4 -e 00:10:00
```

Cut a range with an explicit subtitle and explicit outputs:

```bash
videocut ./movie.mkv \
  -b 00:12:05 -e 00:14:40 \
  -s ./movie.zh-CN.ass \
  -o ./scene.mkv
```

Preview a video-only cut when no same-name subtitle exists:

```bash
videocut ./recording.mp4 -b 00:00:30 -e 00:01:00 --dry-run --json
```

Use exact re-encoding after a copy-mode alignment error:

```bash
videocut ./recording.mp4 -b 00:00:30 -e 00:01:00 --encode
```
