# AI Watch Shorts Video

![AI Watch Shorts Video banner — A plugin that lets your AI watch short videos.](<assets/ai-watch-short-videos-banner.svg>)
<!-- Created with GitHub Repo Banner by Waren Gonzaga: https://ghrb.waren.build -->
<!-- Generator URL: https://ghrb.waren.build/render/banner?header=AI+Watch+Shorts+Video&subheader=A+plugin+that+lets+your+AI+watch+short+videos.&bg=101E35-244872&color=F6FAFF&subheadercolor=C5DCFF&headerfont=Inter&subheaderfont=Inter&stats=false&support=true&watermarkpos=bottom-right -->

A plugin that lets your AI watch short videos. It scans audio and visuals locally, then returns timestamped context for an AI agent.

## ✨ Features

- Works with YouTube Shorts, TikToks, Instagram Reels, and Facebook Reels when the link is supported by `yt-dlp`.
- Scans locally for stream and caption availability, then suggests timestamped visual and audible moments.
- Returns timestamped speech text from published WebVTT captions or local Whisper, plus timestamped on-screen text from local OCR.
- Keeps caption-only extraction as a fast path. Frame images are omitted by default; use `--include-frames` only when images are requested.
- Keeps downloaded media, frames, and JSON manifests in the local cache. Scan does not export frames, transcribe speech, or call an AI model.

## 🚀 Getting Started

Install stable Rust and Cargo, [`yt-dlp`](https://github.com/yt-dlp/yt-dlp#installation), [FFmpeg](https://ffmpeg.org/download.html) including `ffprobe`, and [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) with English (`eng`) language data. Make sure `cargo`, `yt-dlp`, `ffmpeg`, `ffprobe`, and `tesseract` are available on `PATH`. Some YouTube videos also require a [JavaScript runtime supported by yt-dlp](https://github.com/yt-dlp/yt-dlp/wiki/EJS).

Register the marketplace and install the plugin in Codex:

```sh
codex plugin marketplace add warengonzaga/ai-watch-shorts-video
codex plugin add watch-short-videos@wgtechlabs-video-tools
```

Published captions are preferred for speech text. If no usable captions are available, install [OpenAI Whisper](https://github.com/openai/whisper) and its `whisper` command for local speech-to-text; Whisper downloads its multilingual `base` model on first use. Without captions or Whisper, the manifest reports speech as unavailable. If Tesseract or its English data is missing, on-screen text is reported as unavailable. The Python reference CLI requires Python 3.10 or newer.

## 📖 Usage

In a new Codex chat, ask the agent to inspect a video you are authorized to access:

> Use AI Watch Shorts Video to inspect `<VIDEO_URL>` and summarize the spoken content and on-screen text with timestamps.

The default combined analysis returns speech cues and OCR text from bounded timestamp samples. It does not infer full visual meaning. Scan remains available for a compact media report without transcription, OCR, or image output.

From a clone of this repository, you can also run the CLI directly:

```sh
cargo run --quiet --bin watch-short-videos -- extract "VIDEO_URL" --analysis captions
cargo run --quiet --bin watch-short-videos -- extract "VIDEO_URL" --analysis combined
cargo run --quiet --bin watch-short-videos -- extract "VIDEO_URL" --analysis scan
cargo run --quiet --bin watch-short-videos -- extract "VIDEO_URL" --analysis transcript
cargo run --quiet --bin watch-short-videos -- extract "VIDEO_URL" --analysis visual --timestamps 12,28
cargo run --quiet --bin watch-short-videos -- extract "VIDEO_URL" --analysis combined --mode full --include-frames
```

Use `--analysis captions` for published WebVTT text and cue timestamps without downloading video or running FFmpeg, ffprobe, Tesseract, or Whisper. It requires only `yt-dlp` besides the Rust CLI and does not apply the 10-minute media limit. It reports missing or blocked captions instead of silently downloading video or starting transcription.

The CLI prints the path to its JSON manifest. It uses local `yt-dlp`, FFmpeg, and `ffprobe` for extraction. It does not use browser cookies. Availability varies by link and downloader version.

Behavior change: `combined` and `visual` return OCR text instead of saving frame images by default. Use `--include-frames` to save images when they are explicitly needed; otherwise `frames` stays empty and OCR timestamps/text are returned under `on_screen_text`.

Combined and visual analysis use 64×36 grayscale FFmpeg samples, selecting local change peaks above a normalized difference of `0.08` plus evenly spaced samples. Tesseract OCR is capped at 8 frames in `fast` mode or 24 in `full` mode. Identical text lines across adjacent samples are omitted; changed or reappearing lines remain with their sample timestamp. This is sampled OCR, not full-frame coverage or visual understanding. Frame files are temporary and deleted after processing unless `--include-frames` is passed. Use `--timestamps SEC,SEC,...` with visual or combined analysis to choose up to eight OCR moments; add `--include-frames` only when image output is requested. The Rust engine makes these choices locally and does not call an AI model. `--analysis scan` remains a separate low-cost report and does not transcribe or run OCR.

The Python reference is also directly runnable with `python3 -m engine.cli extract "VIDEO_URL"`.

## ⚙️ Configuration

- `--analysis combined` is the default and returns timestamped speech plus on-screen text. `scan` reports media facts without transcription or OCR; `transcript` skips OCR; `visual` runs OCR without speech extraction.
- `--mode fast` samples up to 8 frames; `--mode full` samples up to 24.
- `--timestamps SEC,SEC,...` selects 1–8 distinct OCR moments for visual or combined analysis.
- `--include-frames` saves sampled JPEGs and includes their paths in the manifest. Images are otherwise omitted.
- `--output DIR` sets the cache location. The default is `.watch-short-videos-cache/`; delete that directory to remove downloaded media, frames, and manifests.
- Caption selection prefers creator tracks and then automatic captions. If no usable captions are found, transcript and combined analysis can fall back to local Whisper when it is installed and audio is available.

## 📚 Documentation

- [Codex skill instructions](skills/watch-short-videos/SKILL.md) explain timestamped speech and OCR output and how to request selected timestamps.
- [Clean README specification](https://github.com/wgtechlabs/clean-readme/blob/main/SPECIFICATION.md) defines this README's section structure.
- [GitHub Repo Banner](https://github.com/warengonzaga/github-repo-banner) generates the project banner; its URL is recorded above for reproducibility.

## 🛠️ Development

From the repository root, with Rust, Python 3.10+, FFmpeg, `ffprobe`, and Tesseract with English data installed:

```sh
cargo fmt --all -- --check
cargo test --locked
cargo build --release --locked
cargo run --quiet --locked -- extract --help
python3 -m unittest discover -s tests -v
```

The test suites use local fixtures and do not contact video services. GitHub Actions runs them on Linux and macOS.

### Releases

The **Release** workflow runs on pushes to `main`. It uses Clean Commit messages to calculate the version, updates manifests and the changelog, and publishes the GitHub release.

### Recover a release after its tag was pushed

If the workflow pushed a tag but failed to create the release, verify that the tag points to the intended commit and no release exists for it. Substitute that existing tag for `v0.2.0`:

```sh
gh release create v0.2.0 --repo warengonzaga/ai-watch-shorts-video --verify-tag --generate-notes
```

The [GitHub CLI](https://cli.github.com/manual/gh_release_create) verifies the remote tag and generates release notes without creating or moving the tag.

## 🤝 Contributing

Branch from `dev` and open pull requests against `dev`. Follow [Clean Commit](https://github.com/wgtechlabs/clean-commit) and include the checks you ran.

## 🐛 Issues & Support

Search or open an [issue](https://github.com/warengonzaga/ai-watch-shorts-video/issues). Include your platform, `yt-dlp` version, and the error message. Share only public sample links you are authorized to share.

## 📄 License

Licensed under the [MIT License](LICENSE).

## 👥 Authors & Contributors

Maintained by [Waren Gonzaga](https://github.com/warengonzaga) under [WG Technology Labs](https://github.com/wgtechlabs). See the [contributors](https://github.com/warengonzaga/ai-watch-shorts-video/graphs/contributors).
