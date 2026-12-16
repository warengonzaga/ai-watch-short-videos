# AI Watch Shorts Video

![AI Watch Shorts Video banner — A plugin that lets your AI watch short videos.](<assets/ai-watch-short-videos-banner.svg>)
<!-- Created with GitHub Repo Banner by Waren Gonzaga: https://ghrb.waren.build -->
<!-- Generator URL: https://ghrb.waren.build/render/banner?header=AI+Watch+Shorts+Video&subheader=A+plugin+that+lets+your+AI+watch+short+videos.&bg=101E35-244872&color=F6FAFF&subheadercolor=C5DCFF&headerfont=Inter&subheaderfont=Inter&stats=false&support=true&watermarkpos=bottom-right -->

A plugin that lets your AI watch short videos. It scans audio and visuals locally, then returns timestamped context for an AI agent.

## ✨ Features

- Works with YouTube Shorts, TikToks, Instagram Reels, and Facebook Reels when the link is supported by `yt-dlp`.
- Scans locally for stream and caption availability, then suggests timestamped visual and audible moments.
- Supports caption-only extraction plus scan, transcript, visual, and combined analysis. Transcript can use available WebVTT captions or optional local Whisper.
- Keeps downloaded media, frames, and JSON manifests in the local cache. Scan does not export frames, transcribe speech, or call an AI model.

## 🚀 Getting Started

Install stable Rust and Cargo, [`yt-dlp`](https://github.com/yt-dlp/yt-dlp#installation), and [FFmpeg](https://ffmpeg.org/download.html), including `ffprobe`. Make sure `cargo`, `yt-dlp`, `ffmpeg`, and `ffprobe` are available on `PATH`. Some YouTube videos also require a [JavaScript runtime supported by yt-dlp](https://github.com/yt-dlp/yt-dlp/wiki/EJS).

Register the marketplace and install the plugin in Codex:

```sh
codex plugin marketplace add warengonzaga/ai-watch-shorts-video
codex plugin add watch-short-videos@wgtechlabs-video-tools
```

For local speech-to-text, install [OpenAI Whisper](https://github.com/openai/whisper) and its `whisper` command. Whisper runs locally and downloads its multilingual `base` model on first use. The Python reference CLI requires Python 3.10 or newer.

## 📖 Usage

In a new Codex chat, ask the agent to inspect a video you are authorized to access:

> Use AI Watch Shorts Video to inspect `<VIDEO_URL>`. Scan first, then summarize the relevant moments with timestamps.

The scan returns compact JSON with duration, stream and caption availability, and ranked timestamp candidates. It does not include transcript text or image frames. The agent can use the results to choose transcript, visual, or combined analysis.

From a clone of this repository, you can also run the CLI directly:

```sh
cargo run --quiet --bin watch-short-videos -- extract "VIDEO_URL" --analysis captions
cargo run --quiet --bin watch-short-videos -- extract "VIDEO_URL" --analysis scan
cargo run --quiet --bin watch-short-videos -- extract "VIDEO_URL" --analysis transcript
cargo run --quiet --bin watch-short-videos -- extract "VIDEO_URL" --analysis visual --timestamps 12,28
cargo run --quiet --bin watch-short-videos -- extract "VIDEO_URL" --analysis combined --mode full
```

Use `--analysis captions` for published WebVTT text and cue timestamps without downloading video or running FFmpeg, ffprobe, or Whisper. It requires only `yt-dlp` besides the Rust CLI and does not apply the 10-minute media limit. It reports missing or blocked captions instead of silently downloading video or starting transcription.

The CLI prints the path to its JSON manifest. It uses local `yt-dlp`, FFmpeg, and `ffprobe` for extraction. It does not use browser cookies. Availability varies by link and downloader version.

`--analysis scan` samples four 64×36 grayscale frames for visual changes and looks for caption cue times. When captions are unavailable, bounded local RMS audio sampling suggests audible activity; it does not verify speech or importance. Pixel changes do not establish semantic relevance, and on-screen text is not assessed. Use `--timestamps SEC,SEC,...` with visual or combined analysis to extract up to eight selected frames. Frame-count reductions are only a proxy; token savings have not been measured.

The Python reference is also directly runnable with `python3 -m engine.cli extract "VIDEO_URL"`.

## ⚙️ Configuration

- `--analysis combined` is the default. `scan` reports media facts without exporting frames or invoking Whisper; `transcript` skips frames; `visual` skips captions and transcription.
- `--mode fast` samples up to 8 frames; `--mode full` samples up to 24.
- `--timestamps SEC,SEC,...` selects 1–8 distinct moments for visual or combined analysis.
- `--output DIR` sets the cache location. The default is `.watch-short-videos-cache/`; delete that directory to remove downloaded media, frames, and manifests.
- Caption selection prefers creator tracks and then automatic captions. If no usable captions are found, transcript and combined analysis can fall back to local Whisper when it is installed and audio is available.

## 📚 Documentation

- [Codex skill instructions](skills/watch-short-videos/SKILL.md) explain scan-first analysis and how to request selected timestamps.
- [Clean README specification](https://github.com/wgtechlabs/clean-readme/blob/main/SPECIFICATION.md) defines this README's section structure.
- [GitHub Repo Banner](https://github.com/warengonzaga/github-repo-banner) generates the project banner; its URL is recorded above for reproducibility.

## 🛠️ Development

From the repository root, with Rust, Python 3.10+, FFmpeg, and `ffprobe` installed:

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
