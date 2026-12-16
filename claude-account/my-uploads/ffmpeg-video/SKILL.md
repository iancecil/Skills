---
name: ffmpeg-video
description: Process, edit, convert, and manipulate video and audio files using FFmpeg. Use this skill when the user asks to trim video, merge videos, add watermarks, extract audio, convert video formats, create GIFs from video, add subtitles, resize video, compress video, change framerate, extract frames, concatenate clips, add background music, adjust volume, create timelapse, speed up or slow down video, rotate video, crop video, overlay images on video, or any video/audio processing task. Also trigger for "ffmpeg", "video conversion", "transcode", or batch video operations.
---

# FFmpeg Video Processing

FFmpeg is the universal tool for video/audio processing. Use it for conversion, editing, merging, and effects.

## Check Availability

```bash
ffmpeg -version
# If not installed:
apt-get update && apt-get install -y ffmpeg
```

## Common Operations

### Format Conversion

```bash
# MP4 to WebM
ffmpeg -i input.mp4 -c:v libvpx-vp9 -crf 30 -b:v 0 output.webm

# MP4 to GIF
ffmpeg -i input.mp4 -vf "fps=10,scale=480:-1:flags=lanczos" output.gif

# MOV to MP4
ffmpeg -i input.mov -c:v libx264 -crf 23 -c:a aac output.mp4

# Extract audio only
ffmpeg -i input.mp4 -vn -acodec libmp3lame -q:a 2 output.mp3

# Extract video only (no audio)
ffmpeg -i input.mp4 -an -c:v copy output_silent.mp4
```

### Trim / Cut

```bash
# Cut from 00:01:00 to 00:02:30
ffmpeg -i input.mp4 -ss 00:01:00 -to 00:02:30 -c copy output.mp4

# First 30 seconds
ffmpeg -i input.mp4 -t 30 -c copy output.mp4

# Skip first 10 seconds
ffmpeg -i input.mp4 -ss 10 -c copy output.mp4
```

### Resize / Scale

```bash
# Resize to 1280x720
ffmpeg -i input.mp4 -vf "scale=1280:720" output.mp4

# Resize keeping aspect ratio (width 1280, height auto)
ffmpeg -i input.mp4 -vf "scale=1280:-2" output.mp4

# Scale to 50%
ffmpeg -i input.mp4 -vf "scale=iw/2:ih/2" output.mp4
```

### Speed Changes

```bash
# 2x speed (video + audio)
ffmpeg -i input.mp4 -filter_complex "[0:v]setpts=0.5*PTS[v];[0:a]atempo=2.0[a]" -map "[v]" -map "[a]" output.mp4

# 0.5x speed (slow motion)
ffmpeg -i input.mp4 -filter_complex "[0:v]setpts=2.0*PTS[v];[0:a]atempo=0.5[a]" -map "[v]" -map "[a]" output.mp4
```

### Merge / Concatenate

```bash
# Create file list
echo "file 'clip1.mp4'" > list.txt
echo "file 'clip2.mp4'" >> list.txt
echo "file 'clip3.mp4'" >> list.txt

# Concatenate (same codec/resolution)
ffmpeg -f concat -safe 0 -i list.txt -c copy output.mp4

# Concatenate (different codecs — re-encode)
ffmpeg -f concat -safe 0 -i list.txt -c:v libx264 -crf 23 -c:a aac output.mp4
```

### Overlay / Watermark

```bash
# Add image watermark (bottom-right, with padding)
ffmpeg -i input.mp4 -i watermark.png -filter_complex "overlay=W-w-10:H-h-10" output.mp4

# Add text overlay
ffmpeg -i input.mp4 -vf "drawtext=text='Hello World':fontsize=48:fontcolor=white:x=100:y=100" output.mp4

# Add text with background box
ffmpeg -i input.mp4 -vf "drawtext=text='Title':fontsize=60:fontcolor=white:box=1:boxcolor=black@0.5:boxborderw=10:x=(w-text_w)/2:y=50" output.mp4
```

### Add Audio / Background Music

```bash
# Replace audio
ffmpeg -i video.mp4 -i audio.mp3 -c:v copy -c:a aac -map 0:v:0 -map 1:a:0 output.mp4

# Mix audio (keep original + add music)
ffmpeg -i video.mp4 -i music.mp3 -filter_complex "[0:a][1:a]amix=inputs=2:duration=first:dropout_transition=3[a]" -map 0:v -map "[a]" -c:v copy output.mp4

# Adjust volume
ffmpeg -i input.mp4 -af "volume=0.5" output.mp4
```

### Extract Frames

```bash
# Extract one frame at 5 seconds
ffmpeg -i input.mp4 -ss 5 -vframes 1 frame.png

# Extract all frames (1 per second)
ffmpeg -i input.mp4 -vf "fps=1" frames/frame_%04d.png

# Create thumbnail grid
ffmpeg -i input.mp4 -vf "fps=1/10,scale=320:-1,tile=4x4" thumbnail.png
```

### Create Video from Images

```bash
# Image sequence to video
ffmpeg -framerate 30 -i frame_%04d.png -c:v libx264 -pix_fmt yuv420p output.mp4

# Slideshow (each image for 3 seconds)
ffmpeg -framerate 1/3 -i img_%03d.jpg -c:v libx264 -r 30 -pix_fmt yuv420p slideshow.mp4
```

### Crop / Rotate

```bash
# Crop (width:height:x:y)
ffmpeg -i input.mp4 -vf "crop=640:480:100:50" output.mp4

# Rotate 90° clockwise
ffmpeg -i input.mp4 -vf "transpose=1" output.mp4

# Rotate 180°
ffmpeg -i input.mp4 -vf "transpose=1,transpose=1" output.mp4
```

### Compression

```bash
# Compress with CRF (18=high quality, 28=low quality, 23=default)
ffmpeg -i input.mp4 -c:v libx264 -crf 28 -preset fast -c:a aac -b:a 128k output.mp4

# Two-pass encoding for target bitrate
ffmpeg -i input.mp4 -c:v libx264 -b:v 1M -pass 1 -f null /dev/null
ffmpeg -i input.mp4 -c:v libx264 -b:v 1M -pass 2 output.mp4
```

### Subtitles

```bash
# Burn subtitles into video
ffmpeg -i input.mp4 -vf "subtitles=subs.srt" output.mp4

# Add subtitle stream (soft subs)
ffmpeg -i input.mp4 -i subs.srt -c copy -c:s mov_text output.mp4
```

### Detect Silence

```bash
ffmpeg -i input.mp4 -af silencedetect=noise=-30dB:d=0.5 -f null -
```

## Video Info

```bash
# Get video metadata
ffprobe -v error -show_entries format=duration,size,bit_rate -of default=noprint_wrappers=1 input.mp4

# Get resolution and fps
ffprobe -v error -select_streams v:0 -show_entries stream=width,height,r_frame_rate -of csv=p=0 input.mp4
```

## Tips

- **Use `-c copy`** when possible (no re-encoding = fast and lossless)
- **CRF 18-23** for good quality; 28+ for smaller files
- **`-preset fast`** for faster encoding; `ultrafast` for testing, `slow` for best compression
- **`-pix_fmt yuv420p`** ensures compatibility with most players
- **`-movflags +faststart`** enables progressive playback (good for web)
- Chain filters with commas: `-vf "scale=1280:-2,fps=30,crop=1280:720"`
