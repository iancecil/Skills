---
name: manim-video
description: Create animated explainer videos, mathematical animations, and educational content using Manim (Python). Use this skill when the user asks for math animations, algorithm visualizations, data flow diagrams, neural network animations, educational explainers, concept visualizations, step-by-step walkthroughs, scientific animations, or any content that would benefit from 3Blue1Brown-style animations. Also trigger for "explain visually", "animate this concept", "create a math video", process visualization, architecture diagram animations, or training loop animations.
---

# Manim Video Generation

Create animated explainer videos using Manim — the Python animation engine behind 3Blue1Brown.

## Setup

```bash
# Install system dependencies
apt-get install -y libpango1.0-dev libcairo2-dev ffmpeg 2>/dev/null

# Install Manim (Community Edition)
pip install manim --break-system-packages -q

# Verify
python3 -c "import manim; print(manim.__version__)"
```

**Note**: LaTeX is optional (for MathTex). If unavailable, use `Text` with Unicode for math symbols.

## Core Concepts

### Scene Structure

Every animation lives inside a `Scene` class with a `construct` method:

```python
from manim import *

class MyScene(Scene):
    def construct(self):
        title = Text("Hello Manim!", font_size=72)
        self.play(Write(title))
        self.wait(1)
        self.play(FadeOut(title))
```

### Rendering

```bash
# Low quality preview (fast iteration)
manim -ql scene.py MyScene

# Medium quality
manim -qm scene.py MyScene

# High quality 1080p (final render)
manim -qh scene.py MyScene

# 4K
manim -qk scene.py MyScene

# Output as GIF
manim -ql --format=gif scene.py MyScene
```

Output goes to `media/videos/scene/<quality>/MyScene.mp4`

## Animation Primitives

### Creating Objects

```python
# Text
title = Text("Hello", font_size=48, color=BLUE)
subtitle = Text("World", font_size=36).next_to(title, DOWN)

# Math (requires LaTeX)
equation = MathTex(r"E = mc^2", font_size=64)

# Shapes
circle = Circle(radius=1, color=RED, fill_opacity=0.5)
rect = Rectangle(width=4, height=2, color=GREEN)
arrow = Arrow(LEFT * 2, RIGHT * 2, color=YELLOW)
line = Line(start=LEFT * 3, end=RIGHT * 3)

# Groups
group = VGroup(circle, rect).arrange(RIGHT, buff=1)
```

### Playing Animations

```python
# Appear
self.play(Create(circle))          # Draw shape
self.play(Write(text))             # Write text
self.play(FadeIn(obj))             # Fade in
self.play(GrowFromCenter(obj))     # Grow from center

# Transform
self.play(Transform(obj1, obj2))   # Morph one into another
self.play(ReplacementTransform(a, b))  # Replace

# Move
self.play(obj.animate.shift(RIGHT * 2))
self.play(obj.animate.move_to(ORIGIN))
self.play(obj.animate.scale(2))
self.play(obj.animate.set_color(RED))

# Remove
self.play(FadeOut(obj))
self.play(Uncreate(obj))

# Multiple simultaneous
self.play(FadeIn(a), FadeOut(b), c.animate.shift(UP))

# Timing
self.play(Write(text), run_time=2)
self.wait(1)  # Pause for 1 second
```

### Staged Animations (LaggedStart)

```python
items = VGroup(*[Circle() for _ in range(5)]).arrange(RIGHT)
self.play(LaggedStart(*[FadeIn(item) for item in items], lag_ratio=0.2))
```

### Positioning

```python
# Canvas is ~14.2 × 8 units (16:9). Keep within ±6 horizontal, ±3.5 vertical.
obj.move_to(ORIGIN)              # Center
obj.to_edge(UP)                  # Top edge
obj.to_corner(UL)                # Upper-left corner
obj.next_to(other, RIGHT, buff=0.5)  # Right of other, 0.5 gap
obj.shift(RIGHT * 2 + UP * 1)   # Relative move

# Alignment
VGroup(a, b, c).arrange(DOWN, buff=0.5)  # Stack vertically
VGroup(a, b, c).arrange(RIGHT, buff=1)   # Arrange horizontally
```

## Common Scene Patterns

### Algorithm Step-Through

```python
class AlgorithmDemo(Scene):
    def construct(self):
        title = Text("Binary Search", font_size=48, color=BLUE)
        self.play(Write(title))
        self.wait(0.5)
        self.play(title.animate.to_edge(UP))

        # Create array
        boxes = VGroup(*[
            VGroup(
                Square(side_length=0.8),
                Text(str(v), font_size=24)
            ) for v in [1, 3, 5, 7, 9, 11, 13]
        ]).arrange(RIGHT, buff=0.1).move_to(ORIGIN)

        self.play(Create(boxes))
        self.wait(0.5)

        # Highlight search steps
        for idx in [3, 1, 2]:  # mid, left, right
            highlight = SurroundingRectangle(boxes[idx], color=YELLOW)
            self.play(Create(highlight))
            self.wait(0.5)
            self.play(FadeOut(highlight))
```

### Data Flow / Architecture

```python
class DataFlow(Scene):
    def construct(self):
        # Create nodes
        nodes = {}
        for name, pos in [("Input", LEFT*4), ("Process", ORIGIN), ("Output", RIGHT*4)]:
            box = VGroup(
                RoundedRectangle(width=2.5, height=1, corner_radius=0.2, color=BLUE),
                Text(name, font_size=24)
            ).move_to(pos)
            nodes[name] = box

        # Arrows
        arrows = [
            Arrow(nodes["Input"].get_right(), nodes["Process"].get_left(), color=WHITE),
            Arrow(nodes["Process"].get_right(), nodes["Output"].get_left(), color=WHITE),
        ]

        # Animate
        for name in ["Input", "Process", "Output"]:
            self.play(FadeIn(nodes[name]))
        for arrow in arrows:
            self.play(GrowArrow(arrow))
        self.wait(1)
```

### Comparison (Side-by-Side)

```python
class Comparison(Scene):
    def construct(self):
        left_title = Text("Before", color=RED).to_edge(UP).shift(LEFT * 3)
        right_title = Text("After", color=GREEN).to_edge(UP).shift(RIGHT * 3)
        divider = Line(UP * 3, DOWN * 3, color=GRAY)

        self.play(Create(divider), Write(left_title), Write(right_title))
        # Add content to each side...
```

## Best Practices

1. **Keep text short**: 3-5 words per label, max 2 lines on screen
2. **Stage animations**: Don't show everything at once — use LaggedStart
3. **Use wait()**: Give viewers time to read (0.5-1s per line)
4. **Color code**: Use consistent colors for categories (BLUE=input, GREEN=output, RED=error)
5. **Preview at low quality** (`-ql`) for fast iteration, render final at `-qh`
6. **Canvas bounds**: Stay within ±6 horizontal, ±3.5 vertical
7. **Scene class per concept**: One scene = one focused explanation
8. **No audio in basic workflow**: Add audio post-export if needed

## Limitations

- **3D scenes require OpenGL** — `ThreeDScene` may not work headless. Stick to 2D `Scene` class.
- **Render time scales** — 30s 1080p with many objects can take 1-2 min
- **LaTeX optional** — Fall back to `Text` with Unicode if no LaTeX distribution
- **No interactivity** — Output is a static video file

## Color Constants

`RED, GREEN, BLUE, YELLOW, WHITE, GRAY, PURPLE, ORANGE, PINK, TEAL, GOLD, MAROON`

Dark variants: `DARK_BLUE, DARK_BROWN, DARK_GRAY, DARK_GREEN`
Light variants: `LIGHT_BROWN, LIGHT_GRAY, LIGHT_PINK`
