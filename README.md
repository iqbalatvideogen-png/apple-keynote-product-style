# Product & Repo Launch 3D

> Studio-lit 3D product, app and GitHub-repo launch films and teasers.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Explainer animation styles). Version 1.3.1.

Directs and renders Apple-keynote-style 3D product launch films in code: a studio cyclorama, PBR materials (anodised metal, glass, fabric, emissive light rings), a dark-to-light reveal, turntable orbit, three feature callouts with leader lines and a hero lockup, in 16:9 and 9:16. Also turns a software repository into a launch film (read the README, pick three features, write the copy, build the shots). Use when the user asks for a "product launch video", "product reveal", "Apple-style ad", "keynote style 3D", "hero product shot", "turntable render", "launch trailer for my app/repo/CLI", "Product Hunt video" or "3D device showcase".

## Demo film

[![Kelvo: Light That Keeps Time](examples/demo/preview.gif)](examples/demo/demo-16x9.mp4)

**Kelvo: Light That Keeps Time**: A keynote-style launch film for an invented desk lamp: a reveal from darkness, three features with callouts, and a hero lockup.
34 s · 16:9 · no narration, the script is shown as captions (CC) · [watch the full film](examples/demo/demo-16x9.mp4) · [captions file](examples/demo/cc.srt) · [poster](examples/demo/poster.jpg)

The film is rendered entirely from code by this skill ([`demo.html`](examples/demo/demo.html)). Rebuild it from the
central repository with `python3 tools/make_demo.py apple-keynote-product-style`.

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/apple-keynote-product-style.git ~/.claude/skills/apple-keynote-product-style
```

Project-only install: clone into `<your-project>/.claude/skills/apple-keynote-product-style` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `apple-keynote-product-style` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the apple-keynote-product-style skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  cli-tool-launch.md
  demo/
    cc.srt
    demo-16x9.mp4
    demo.html
    demo.json
    poster.jpg
    preview.gif
    readcheck.json
references/
  lighting-and-materials.md
  repo-to-launch.md
templates/
  scene.html
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Inspired by the publicly visible techniques of Apple-style keynotes. This is an independent, original skill: it is not affiliated with or endorsed by them, and it contains none of their assets. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
