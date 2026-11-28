# Quick Install Guide

Concise installation and verification commands for tools listed in [README.md](README.md).

---

## 1. OpenCodeReview (`alibaba/open-code-review`)

**Prerequisites:** Node.js, Git >= 2.41.

### Install CLI

```bash
npm install -g @alibaba-group/open-code-review
ocr version
```

### Add Agent Skills (Delegation Mode — No Separate API Key Required)

Install the portable agent skill using the skills CLI (or copy `skills/open-code-review-delegate` from the repository into your agent's skills directory):

```bash
npx skills add alibaba/open-code-review --skill open-code-review-delegate
```

### Verify in Any Git Repository

```bash
ocr delegate preview
ocr delegate preview --from main
```

If you later want standalone CLI reviews (`ocr review` / `ocr scan`) using your own model endpoint:

```bash
ocr config provider
ocr config model
```

---

## 2. FFmpeg Skill (`kajisho5/ffmpeg-skill`)

**Prerequisites:** Python 3.10+, FFmpeg 6.1+ (with `ffprobe` on `PATH`).

### Install CLI & Skill (Without Starting an Extra MCP Daemon)

```bash
npm install -g ffmpeg-skill

# Install into a specific agent skills directory (example: ~/.agents/skills)
ffmpeg-skill --dir ~/.agents/skills
```

### Verify Capabilities

```bash
ffmpeg-skill doctor
```

Make sure `missing required: none` is reported before running batch edits.
