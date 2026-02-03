# How to Build a Podcast Transcripts Archive

A step-by-step guide to creating a structured, AI-friendly podcast transcripts repository like this one.

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Getting Started](#getting-started)
3. [Gathering Transcripts](#gathering-transcripts)
4. [Gathering Metadata](#gathering-metadata)
5. [File Format Specification](#file-format-specification)
6. [Scripts & Automation](#scripts--automation)
7. [Quality Checklist](#quality-checklist)
8. [Maintenance](#maintenance)

---

## Architecture Overview

### Why This Structure Works

```
my-podcast-transcripts/
├── README.md                    # Project documentation
├── PODCAST_ARCHIVE_GUIDE.md     # This guide (optional to include)
└── episodes/                    # All episodes in flat structure
    ├── guest-name/
    │   └── transcript.md
    ├── another-guest/
    │   └── transcript.md
    └── ...
```

**Design Principles:**

| Principle | Rationale |
|-----------|-----------|
| Flat folder structure | Easy programmatic traversal, no nested complexity |
| One folder per episode | Clear organization, handles multiple files per episode if needed |
| Single `transcript.md` file | Consistent naming, simple to find |
| YAML frontmatter | Machine-readable metadata, human-readable too |
| Markdown format | Universal compatibility, renders nicely on GitHub |
| Timestamped content | Enables time-based search and navigation |

### What You'll End Up With

- A Git repository with all episodes
- Structured metadata for every episode (searchable, filterable)
- Full transcripts optimized for AI/LLM consumption
- Easy to update and maintain over time

---

## Getting Started

### Step 1: Create Your Repository

```bash
# Create the project
mkdir my-podcast-transcripts
cd my-podcast-transcripts

# Initialize git
git init

# Create the structure
mkdir episodes
touch README.md
```

### Step 2: Create Your README

Use this template for your `README.md`:

```markdown
# [Podcast Name] Transcripts Archive

A comprehensive archive of transcripts from [Podcast Name](YOUTUBE_OR_WEBSITE_URL),
organized for easy use with AI coding assistants and language models.

## About [Podcast Name]

[Brief description of the podcast and its focus]

## Repository Structure

\`\`\`
episodes/
├── guest-name/
│   └── transcript.md
└── ...
\`\`\`

Each episode folder contains a `transcript.md` file with:

1. **YAML Frontmatter** - Structured metadata
2. **Transcript Content** - Full timestamped transcript

## Metadata Fields

| Field | Description |
|-------|-------------|
| guest | Name of the guest(s) |
| title | Full episode title |
| youtube_url | Link to the video/audio |
| video_id | YouTube video ID (if applicable) |
| description | Episode description |
| duration_seconds | Length in seconds |
| duration | Human-readable duration (HH:MM:SS) |
| view_count | Views at time of archival |
| channel | Channel/podcast name |
| keywords | Topic tags for searching |

## Episode Count

This archive contains **[X] transcripts**.

## Disclaimer

This archive is for educational and research purposes. All content belongs to
[Podcast Name] and the respective guests.
```

---

## Gathering Transcripts

You have several options depending on your source material and budget.

### Option A: YouTube Auto-Captions (Free)

Best for: YouTube-based podcasts with decent auto-captions

```bash
# Install yt-dlp
pip install yt-dlp

# Download captions for a single video
yt-dlp --write-auto-sub --sub-lang en --skip-download "https://www.youtube.com/watch?v=VIDEO_ID"

# Download captions for an entire playlist
yt-dlp --write-auto-sub --sub-lang en --skip-download "https://www.youtube.com/playlist?list=PLAYLIST_ID"

# Download captions for all videos from a channel
yt-dlp --write-auto-sub --sub-lang en --skip-download "https://www.youtube.com/@ChannelName"
```

**Pros:** Free, fast, covers entire back catalog
**Cons:** No speaker labels, accuracy varies, may need cleanup

### Option B: OpenAI Whisper (Free, Local)

Best for: Audio files you have locally, high accuracy needs

```bash
# Install whisper
pip install openai-whisper

# Transcribe an audio file
whisper episode.mp3 --model medium --output_format txt

# For better accuracy (slower)
whisper episode.mp3 --model large --output_format txt
```

**Pros:** High accuracy, free, runs locally
**Cons:** Slow on CPU, no speaker diarization built-in

### Option C: AssemblyAI (Paid API)

Best for: Production quality, speaker labels needed

```python
import assemblyai as aai

aai.settings.api_key = "YOUR_API_KEY"

transcriber = aai.Transcriber()
transcript = transcriber.transcribe(
    "https://audio-url-or-file-path",
    config=aai.TranscriptionConfig(speaker_labels=True)
)

for utterance in transcript.utterances:
    print(f"[{utterance.start // 1000 // 60:02d}:{utterance.start // 1000 % 60:02d}] Speaker {utterance.speaker}:")
    print(utterance.text)
```

**Pros:** Speaker diarization, high accuracy, timestamps
**Cons:** Costs money (~$0.37/hour)

### Option D: Descript / Otter.ai (Paid Services)

Best for: Non-technical users, GUI preference

- Upload audio/video files
- Export transcripts as text
- Usually includes speaker labels

### Converting Caption Files to Clean Text

YouTube captions come in `.vtt` format. Here's how to clean them:

```python
import re

def vtt_to_clean_text(vtt_content):
    """Convert VTT caption file to clean transcript text."""
    lines = vtt_content.split('\n')
    transcript_lines = []

    for line in lines:
        # Skip metadata lines
        if line.startswith('WEBVTT') or '-->' in line or line.strip() == '':
            continue
        if re.match(r'^\d+$', line.strip()):  # Skip line numbers
            continue
        # Remove timestamp tags like <00:00:01.234>
        clean_line = re.sub(r'<[^>]+>', '', line)
        if clean_line.strip():
            transcript_lines.append(clean_line.strip())

    return ' '.join(transcript_lines)
```

---

## Gathering Metadata

### From YouTube API

```python
from googleapiclient.discovery import build
import isodate  # pip install isodate

def get_youtube_metadata(video_id, api_key):
    """Fetch metadata for a YouTube video."""
    youtube = build('youtube', 'v3', developerKey=api_key)

    request = youtube.videos().list(
        part='snippet,contentDetails,statistics',
        id=video_id
    )
    response = request.execute()

    if not response['items']:
        return None

    item = response['items'][0]
    snippet = item['snippet']
    stats = item['statistics']
    content = item['contentDetails']

    # Parse ISO 8601 duration
    duration = isodate.parse_duration(content['duration'])
    total_seconds = int(duration.total_seconds())
    hours, remainder = divmod(total_seconds, 3600)
    minutes, seconds = divmod(remainder, 60)

    if hours > 0:
        duration_str = f"{hours}:{minutes:02d}:{seconds:02d}"
    else:
        duration_str = f"{minutes}:{seconds:02d}"

    return {
        'title': snippet['title'],
        'description': snippet['description'],
        'youtube_url': f"https://www.youtube.com/watch?v={video_id}",
        'video_id': video_id,
        'duration_seconds': total_seconds,
        'duration': duration_str,
        'view_count': int(stats.get('viewCount', 0)),
        'channel': snippet['channelTitle'],
    }
```

### Getting a YouTube API Key

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project
3. Enable "YouTube Data API v3"
4. Create credentials (API Key)
5. Store securely (don't commit to git!)

### Extracting Guest Names

Guest names often need manual extraction or pattern matching:

```python
import re

def extract_guest_from_title(title):
    """Try to extract guest name from episode title."""

    # Common patterns:
    # "Guest Name on Topic..."
    # "Guest Name: Topic..."
    # "Guest Name | Topic..."
    # "Ep 123: Guest Name on Topic"

    patterns = [
        r'^(?:Ep\.?\s*\d+[:\s]+)?([A-Z][a-z]+ [A-Z][a-z]+(?:\s+[A-Z][a-z]+)?)\s+(?:on|:|\|)',
        r'^([A-Z][a-z]+ [A-Z][a-z]+)\s*[-–—]',
    ]

    for pattern in patterns:
        match = re.match(pattern, title)
        if match:
            return match.group(1)

    return None  # Manual intervention needed
```

### Generating Keywords

You can use an LLM to generate keywords, or extract manually:

```python
# Common podcast topic keywords to look for
KEYWORD_VOCABULARY = [
    # Business/Product
    'product management', 'growth', 'retention', 'acquisition',
    'product-market fit', 'startup', 'scaling', 'fundraising',
    'leadership', 'management', 'hiring', 'culture', 'strategy',

    # Technical
    'engineering', 'architecture', 'data', 'analytics', 'AI',
    'machine learning', 'infrastructure', 'security',

    # Marketing
    'marketing', 'brand', 'content', 'SEO', 'advertising',
    'social media', 'community',
]

def extract_keywords(transcript_text, vocabulary=KEYWORD_VOCABULARY):
    """Find which keywords from vocabulary appear in transcript."""
    text_lower = transcript_text.lower()
    found = []
    for keyword in vocabulary:
        if keyword.lower() in text_lower:
            found.append(keyword)
    return found
```

---

## File Format Specification

### Folder Naming Convention

```
guest-name/           # Standard: lowercase, hyphens
guest-name-20/        # Return guest (2nd appearance)
guest-name-30/        # Return guest (3rd appearance)
first-last-second/    # Multiple guests
special-episode/      # Non-guest episodes
```

Rules:
- All lowercase
- Spaces become hyphens
- Remove special characters
- Use `-20`, `-30`, etc. for return guests
- Keep it short but identifiable

### transcript.md Format

```markdown
---
guest: Guest Full Name
title: "Full Episode Title - Can Include: Colons and Special Characters"
youtube_url: https://www.youtube.com/watch?v=VIDEO_ID
video_id: VIDEO_ID
description: |
  Multi-line description goes here.
  Can span multiple lines using the pipe character.
duration_seconds: 3600
duration: "1:00:00"
view_count: 50000
channel: Your Podcast Name
keywords:
  - keyword one
  - keyword two
  - keyword three
---

# Full Episode Title

## Transcript

[00:00:00] Host Name:
Welcome to the show. Today we're talking with Guest Name about...

[00:00:15] Guest Name:
Thanks for having me. I'm excited to be here...

[00:01:30] Host Name:
Let's dive into our first topic...
```

### Timestamp Format

Use `[HH:MM:SS]` format consistently:

```
[00:00:00]  - Start of episode
[00:05:30]  - 5 minutes 30 seconds
[01:15:45]  - 1 hour 15 minutes 45 seconds
```

### Speaker Labels

```
[00:00:00] Speaker Name:
What they said goes here. Continue on the same line or next line,
but always start a new timestamp block for the next speaker.

[00:00:30] Other Speaker:
Their response here...
```

---

## Scripts & Automation

### Complete Pipeline Script

```python
#!/usr/bin/env python3
"""
Podcast Transcript Archive Builder

Usage:
    python build_archive.py --channel "https://www.youtube.com/@ChannelName"
    python build_archive.py --playlist "PLAYLIST_ID"
    python build_archive.py --video "VIDEO_ID"
"""

import os
import re
import yaml
import subprocess
from pathlib import Path

def sanitize_folder_name(name):
    """Convert a name to a valid folder name."""
    # Lowercase
    name = name.lower()
    # Replace spaces and underscores with hyphens
    name = re.sub(r'[\s_]+', '-', name)
    # Remove special characters
    name = re.sub(r'[^a-z0-9-]', '', name)
    # Remove multiple consecutive hyphens
    name = re.sub(r'-+', '-', name)
    # Remove leading/trailing hyphens
    name = name.strip('-')
    return name

def create_transcript_file(episode_folder, metadata, transcript_text):
    """Create a transcript.md file for an episode."""
    folder_path = Path(f"episodes/{episode_folder}")
    folder_path.mkdir(parents=True, exist_ok=True)

    # Format the YAML frontmatter
    frontmatter = yaml.dump(
        metadata,
        default_flow_style=False,
        allow_unicode=True,
        sort_keys=False
    )

    content = f"""---
{frontmatter}---

# {metadata['title']}

## Transcript

{transcript_text}
"""

    filepath = folder_path / "transcript.md"
    with open(filepath, 'w', encoding='utf-8') as f:
        f.write(content)

    print(f"Created: {filepath}")
    return filepath

def download_captions(video_id, output_dir="."):
    """Download YouTube captions using yt-dlp."""
    url = f"https://www.youtube.com/watch?v={video_id}"
    cmd = [
        "yt-dlp",
        "--write-auto-sub",
        "--sub-lang", "en",
        "--skip-download",
        "--output", f"{output_dir}/{video_id}",
        url
    ]
    subprocess.run(cmd, capture_output=True)

    # Find the downloaded caption file
    for ext in ['.en.vtt', '.en.srt']:
        caption_file = Path(f"{output_dir}/{video_id}{ext}")
        if caption_file.exists():
            return caption_file
    return None

def format_timestamp(seconds):
    """Convert seconds to HH:MM:SS format."""
    hours, remainder = divmod(int(seconds), 3600)
    minutes, secs = divmod(remainder, 60)
    return f"{hours:02d}:{minutes:02d}:{secs:02d}"

# Example usage
if __name__ == "__main__":
    # Example metadata
    metadata = {
        'guest': 'Example Guest',
        'title': 'Example Episode Title',
        'youtube_url': 'https://www.youtube.com/watch?v=example',
        'video_id': 'example',
        'description': 'Episode description here.',
        'duration_seconds': 3600,
        'duration': '1:00:00',
        'view_count': 10000,
        'channel': 'My Podcast',
        'keywords': ['topic1', 'topic2']
    }

    transcript = """[00:00:00] Host:
Welcome to the show!

[00:00:10] Guest:
Thanks for having me.
"""

    folder_name = sanitize_folder_name(metadata['guest'])
    create_transcript_file(folder_name, metadata, transcript)
```

### Batch Processing Script

```python
#!/usr/bin/env python3
"""Process multiple episodes from a list."""

import json
from pathlib import Path

def process_episode_list(episodes_json_path):
    """
    Process episodes from a JSON file.

    Expected JSON format:
    [
        {
            "video_id": "abc123",
            "guest": "Guest Name",
            "transcript_file": "path/to/transcript.txt"
        },
        ...
    ]
    """
    with open(episodes_json_path) as f:
        episodes = json.load(f)

    for episode in episodes:
        print(f"Processing: {episode['guest']}")
        # Add your processing logic here
        # 1. Fetch metadata from YouTube
        # 2. Read/download transcript
        # 3. Create transcript.md file

if __name__ == "__main__":
    process_episode_list("episodes_to_process.json")
```

---

## Quality Checklist

Before considering your archive complete, verify:

### Metadata Quality
- [ ] Every episode has complete YAML frontmatter
- [ ] All YouTube URLs are valid and correct
- [ ] Guest names are consistent (same guest = same spelling)
- [ ] Durations match actual episode length
- [ ] Keywords are relevant and consistent

### Transcript Quality
- [ ] Timestamps are properly formatted `[HH:MM:SS]`
- [ ] Speaker labels are correct and consistent
- [ ] No obvious transcription errors in titles/names
- [ ] Special characters are properly escaped in YAML

### Repository Quality
- [ ] README.md is complete and accurate
- [ ] Episode count in README matches actual count
- [ ] No duplicate episodes
- [ ] Folder names follow convention
- [ ] Git history is clean

### Validation Script

```python
#!/usr/bin/env python3
"""Validate all transcripts in the archive."""

import os
import yaml
from pathlib import Path

REQUIRED_FIELDS = [
    'guest', 'title', 'youtube_url', 'video_id',
    'description', 'duration_seconds', 'duration',
    'view_count', 'channel', 'keywords'
]

def validate_transcript(filepath):
    """Validate a single transcript file."""
    errors = []

    with open(filepath, 'r', encoding='utf-8') as f:
        content = f.read()

    # Check frontmatter exists
    if not content.startswith('---'):
        errors.append("Missing YAML frontmatter")
        return errors

    parts = content.split('---')
    if len(parts) < 3:
        errors.append("Invalid frontmatter format")
        return errors

    # Parse and validate frontmatter
    try:
        metadata = yaml.safe_load(parts[1])
    except yaml.YAMLError as e:
        errors.append(f"YAML parse error: {e}")
        return errors

    # Check required fields
    for field in REQUIRED_FIELDS:
        if field not in metadata:
            errors.append(f"Missing field: {field}")
        elif metadata[field] is None:
            errors.append(f"Empty field: {field}")

    # Validate YouTube URL format
    if 'youtube_url' in metadata:
        if not metadata['youtube_url'].startswith('https://www.youtube.com/watch?v='):
            errors.append("Invalid YouTube URL format")

    # Check transcript has content
    transcript = '---'.join(parts[2:])
    if len(transcript.strip()) < 100:
        errors.append("Transcript appears too short")

    return errors

def validate_archive(episodes_dir="episodes"):
    """Validate all transcripts in the archive."""
    episodes_path = Path(episodes_dir)

    total = 0
    errors_found = 0

    for episode_dir in sorted(episodes_path.iterdir()):
        if not episode_dir.is_dir():
            continue

        transcript_path = episode_dir / "transcript.md"
        if not transcript_path.exists():
            print(f"MISSING: {episode_dir.name}/transcript.md")
            errors_found += 1
            continue

        total += 1
        errors = validate_transcript(transcript_path)

        if errors:
            errors_found += 1
            print(f"ERRORS in {episode_dir.name}:")
            for error in errors:
                print(f"  - {error}")

    print(f"\nValidated {total} episodes, {errors_found} with errors")

if __name__ == "__main__":
    validate_archive()
```

---

## Maintenance

### Adding New Episodes

1. Download/create the transcript
2. Fetch metadata from YouTube
3. Create the folder and `transcript.md`
4. Validate the new file
5. Update episode count in README
6. Commit and push

### Handling Return Guests

When a guest appears multiple times:

```
episodes/
├── guest-name/          # First appearance
├── guest-name-20/       # Second appearance
├── guest-name-30/       # Third appearance
└── guest-name-40/       # Fourth appearance
```

### Fixing Metadata Errors

Common issues to watch for:
- Wrong YouTube URL (video ID mismatch)
- Incorrect view counts
- Duration mismatches
- Typos in guest names

### Keeping Up to Date

Set a reminder to:
- Add new episodes periodically (weekly/monthly)
- Update view counts if desired (optional)
- Fix any reported issues

---

## Resources

### Tools
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) - Download YouTube videos and captions
- [OpenAI Whisper](https://github.com/openai/whisper) - Local transcription
- [AssemblyAI](https://www.assemblyai.com/) - Transcription API with speaker diarization

### APIs
- [YouTube Data API](https://developers.google.com/youtube/v3) - Video metadata

### References
- [YAML Specification](https://yaml.org/spec/)
- [CommonMark Markdown](https://commonmark.org/)

---

## Example: This Repository

This guide was created for the Lenny's Podcast Transcripts Archive, which contains 303 episodes. You can reference any episode in the `episodes/` folder as a working example of the format.

**Stats from this archive:**
- 303 total episodes
- ~35 MB total size
- ~197,000 lines of content
- 100% metadata coverage
- Consistent keyword tagging

---

*Created as part of the Lenny's Podcast Transcripts Archive project.*
