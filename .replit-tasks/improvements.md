> **REPLIT AGENT — START BUILDING IMMEDIATELY**
> Read this entire file, then start on Task 1 right now. Do not ask questions. Do not wait for input. Build everything in the task list, commit each completed task with prefix `replit: `, and push to main. When all tasks are done, run the project and verify it works.


# Thumbnail Generator Pipeline — Replit Agent Build Spec

Build from scratch. Commit with "replit: " prefix.

## Purpose
Auto-generates click-optimized thumbnails for YouTube, TikTok, Instagram, and blog posts. Combines AI image generation (fal.ai/Replicate) with text overlay using Pillow. Tested CTR patterns baked in.

## Stack
- Python 3.11+, Pillow>=10.4.0, fal-client, requests, anthropic, python-dotenv

## Tasks

### 1. text_analyzer.py
Uses Claude to analyze a title/topic and suggest thumbnail concepts:
```python
def suggest_concepts(title: str, platform="youtube|tiktok|instagram", count=3) -> list[dict]:
    """Returns [{concept, emotion, colors, text_overlay, background_description}]"""
```
System: "You are a YouTube thumbnail expert. For the title '{title}', suggest {count} thumbnail concepts optimized for {platform} CTR. Include: visual concept, dominant emotion (shock/curiosity/joy), color palette, 3-5 word text overlay, background scene description."

### 2. image_generator.py
Generate background image via fal.ai:
```python
def generate_background(description: str, platform="youtube") -> str:
    """Returns local image path. youtube=1280x720, tiktok=1080x1920, instagram=1080x1080"""
```
Platform → dimensions mapping. Uses `fal-ai/flux/dev`.

### 3. text_overlay.py
Pillow-based text overlay with CTR-optimized styles:
```python
STYLES = {
    "youtube-shock": {"font_size": 72, "color": "#FFD700", "stroke_color": "#000", "stroke_width": 4, "position": "bottom-left"},
    "tiktok-bold": {"font_size": 96, "color": "#FFFFFF", "stroke_color": "#000", "stroke_width": 6, "position": "center"},
    "instagram-clean": {"font_size": 48, "color": "#FFFFFF", "stroke_color": None, "position": "bottom-center"},
}
def add_text(image_path, text, style="youtube-shock") -> str:
    """Returns path to image with text burned in."""
```
Download Geist font or use system font fallback.

### 4. batch_generator.py
Generate multiple thumbnails for A/B testing:
```python
def generate_ab_set(title: str, platform="youtube", count=3) -> list[str]:
    """Generates 3 thumbnail variants. Returns list of output paths."""
```

### 5. main.py CLI
```
python main.py generate --title "I made $10k with AI images" --platform youtube
python main.py batch --titles titles.txt --platform tiktok
python main.py ab-test --title "NYC hidden spots" --platform instagram --count 3
```

### 6. titles.txt (example)
10 example titles across different niches.

### 7. requirements.txt
```
Pillow>=10.4.0
fal-client>=0.5.0
anthropic>=0.39.0
requests>=2.31.0
python-dotenv>=1.0.0
```

### 8. .env.example
```
ANTHROPIC_API_KEY=
FAL_KEY=
```