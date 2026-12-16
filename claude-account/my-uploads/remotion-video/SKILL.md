---
name: remotion-video
description: Create programmatic videos using React and Remotion. Use this skill whenever the user asks to create a video, animation, motion graphics, promo video, explainer video, marketing video, product demo video, social media video, or any visual content that should be rendered as MP4/WebM. Also trigger for video editing with code, animated presentations, data-driven videos, personalized video generation, video templates, or anything involving Remotion, React video, or programmatic video creation. Even if the user just says "make me a video" or "create an animation", use this skill.
---

# Remotion Video Generation

Create professional videos programmatically using React and Remotion.

## What is Remotion?

Remotion is a framework for creating videos programmatically using React. Each frame of the video is a React component. You write JSX, style with CSS/Tailwind, animate with interpolation functions, then render to MP4/WebM/GIF.

**Key insight**: A video is a function of images over time. If you change content every frame, you get animation.

## Quick Start

### Project Setup

```bash
npx create-video@latest
# Select "Blank" template
# Say yes to TailwindCSS
# Say yes to install Skills
cd my-video
npm install
npm run dev  # Start Remotion Studio preview
```

### Project Structure

```
my-video/
├── public/              # Static assets (images, audio, video files)
├── src/
│   ├── Root.tsx         # Register all compositions here
│   ├── MyComposition.tsx # Your video component
│   └── ...
├── package.json
└── remotion.config.ts
```

## Core Concepts

### 1. Compositions

A composition = React component + video metadata (dimensions, duration, fps).

```tsx
import { Composition } from 'remotion';
import { MyVideo } from './MyVideo';

export const RemotionRoot = () => {
  return (
    <Composition
      id="MyVideo"
      component={MyVideo}
      durationInFrames={150}  // 5 seconds at 30fps
      fps={30}
      width={1920}
      height={1080}
    />
  );
};
```

### 2. Frames and Time

Everything is frame-based. At 30fps, frame 30 = 1 second.

```tsx
import { useCurrentFrame, useVideoConfig } from 'remotion';

const MyVideo = () => {
  const frame = useCurrentFrame();
  const { fps, durationInFrames, width, height } = useVideoConfig();
  const seconds = frame / fps;
  return <div>Frame: {frame}, Time: {seconds}s</div>;
};
```

### 3. Interpolation (Animation)

Map frame ranges to value ranges for smooth animations.

```tsx
import { interpolate, useCurrentFrame } from 'remotion';

const MyVideo = () => {
  const frame = useCurrentFrame();

  // Fade in from frame 0-30
  const opacity = interpolate(frame, [0, 30], [0, 1], {
    extrapolateRight: 'clamp',
  });

  // Slide in from left
  const translateX = interpolate(frame, [0, 30], [-100, 0], {
    extrapolateRight: 'clamp',
  });

  return (
    <div style={{ opacity, transform: `translateX(${translateX}px)` }}>
      Hello World
    </div>
  );
};
```

### 4. Spring Animations

Physics-based, natural-feeling animations.

```tsx
import { spring, useCurrentFrame, useVideoConfig } from 'remotion';

const MyVideo = () => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();

  const scale = spring({
    frame,
    fps,
    config: { damping: 10, stiffness: 100, mass: 0.5 },
  });

  return (
    <div style={{ transform: `scale(${scale})` }}>
      Bouncy!
    </div>
  );
};
```

### 5. Sequences (Timing/Ordering)

Time-shift children to appear at specific frames.

```tsx
import { Sequence } from 'remotion';

const MyVideo = () => (
  <>
    <Sequence from={0} durationInFrames={60}>
      <TitleSlide />
    </Sequence>
    <Sequence from={60} durationInFrames={90}>
      <ContentSlide />
    </Sequence>
    <Sequence from={150} durationInFrames={60}>
      <OutroSlide />
    </Sequence>
  </>
);
```

### 6. Series (Sequential without manual offsets)

```tsx
import { Series } from 'remotion';

const MyVideo = () => (
  <Series>
    <Series.Sequence durationInFrames={60}>
      <Intro />
    </Series.Sequence>
    <Series.Sequence durationInFrames={90}>
      <MainContent />
    </Series.Sequence>
    <Series.Sequence durationInFrames={60}>
      <Outro />
    </Series.Sequence>
  </Series>
);
```

### 7. Media: Images, Video, Audio

```tsx
import { Img, OffthreadVideo, Audio, staticFile } from 'remotion';

// Images - use <Img> to wait for load
<Img src={staticFile('logo.png')} />

// Video - synchronized with Remotion's timeline
<OffthreadVideo src={staticFile('background.mp4')} />

// Audio
<Audio src={staticFile('music.mp3')} volume={0.5} />
```

### 8. Color Interpolation

```tsx
import { interpolateColors, useCurrentFrame } from 'remotion';

const color = interpolateColors(
  frame,
  [0, 50, 100],
  ['#ff0000', '#00ff00', '#0000ff']
);
```

## Rendering

```bash
# Render to MP4
npx remotion render MyVideo out/video.mp4

# Render specific frames
npx remotion render MyVideo out/video.mp4 --frames=0-90

# Render as GIF
npx remotion render MyVideo out/video.gif --image-format=png

# Render with custom resolution
npx remotion render MyVideo out/video.mp4 --width=1080 --height=1920
```

## Best Practices

1. **Keep it simple**: Text appearing, typing effects, clean transitions work best
2. **Use `extrapolateRight: 'clamp'`** to prevent values from overshooting
3. **Put assets in `/public`** and reference with `staticFile()`
4. **Use Sequences** to organize scenes — keeps components clean
5. **Use spring()** for natural motion instead of linear interpolation
6. **Parametrize with Zod schemas** for reusable, data-driven templates
7. **Use TailwindCSS** for rapid styling (if installed)
8. **Preview constantly** with `npm run dev` — Remotion Studio gives instant feedback

## Common Patterns

### Typewriter Effect
```tsx
const text = "Hello World";
const charsShown = Math.floor(interpolate(frame, [0, 60], [0, text.length], {
  extrapolateRight: 'clamp',
}));
return <p>{text.slice(0, charsShown)}</p>;
```

### Staggered List Animation
```tsx
{items.map((item, i) => {
  const delay = i * 10;
  const opacity = interpolate(frame, [delay, delay + 20], [0, 1], {
    extrapolateLeft: 'clamp', extrapolateRight: 'clamp',
  });
  return <div key={i} style={{ opacity }}>{item}</div>;
})}
```

### Scene with Background + Overlays
```tsx
<AbsoluteFill style={{ backgroundColor: '#0a0a0a' }}>
  <OffthreadVideo src={staticFile('bg.mp4')} style={{ opacity: 0.3 }} />
  <AbsoluteFill style={{ justifyContent: 'center', alignItems: 'center' }}>
    <h1 style={{ color: 'white', fontSize: 80 }}>Your Title</h1>
  </AbsoluteFill>
</AbsoluteFill>
```

## Additional Resources

For detailed rules on specific topics, consult the official Remotion Agent Skills:
- **Subtitles/Captions**: `@remotion/captions` package
- **3D content**: Three.js + React Three Fiber integration
- **Audio visualization**: Spectrum bars, waveforms, bass-reactive effects
- **Voiceover**: ElevenLabs TTS integration
- **Maps**: Mapbox animation
- **Lottie**: Embedding Lottie animations
- **FFmpeg**: Video trimming, silence detection — see ffmpeg-video skill
- **Light leaks**: `@remotion/light-leaks` overlay effects

## Remotion Docs Access

Any Remotion doc URL can be fetched as markdown by appending `.md`:
- `remotion.dev/docs/player.md` → raw markdown
- Full API reference: `remotion.dev/docs/api`
