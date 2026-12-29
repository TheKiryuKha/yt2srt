# yt2srt

Copy a YouTube link, run `yt2srt`, and get an SRT file with timestamps. Speech recognition runs locally on your Mac.

## What is in the box

* [yt-dlp](https://github.com/yt-dlp/yt-dlp) downloads the audio track from a single video.
* [MLX Whisper](https://github.com/ml-explore/mlx-examples/tree/main/whisper) detects the language and transcribes the audio from scratch, even when YouTube captions are available.
* The script prints the full path to `transcript.srt` and removes the temporary audio file.

## Installation guide

You'll need a Mac with Apple Silicon, Git and [Homebrew](https://brew.sh/).

1. Install the dependencies.

   ```sh
   brew install ffmpeg node uv
   uv tool install --python 3.12 'yt-dlp[default]'
   uv tool install --python 3.12 mlx-whisper
   ```

2. Clone the repository and link the script into [uv's executable directory](https://docs.astral.sh/uv/guides/tools/) so you can run it from anywhere.

   ```sh
   git clone https://github.com/TheKiryuKha/yt2srt.git
   cd yt2srt
   ln -s "$PWD/yt2srt" "$(uv tool dir --bin)/yt2srt"
   ```

If uv warns that its executable directory is missing from `PATH`, run `uv tool update-shell` and open a new terminal.

## Usage guide

Copy a single YouTube link to your clipboard, then run this command in any directory.

```sh
yt2srt
```

Or pass the URL directly. Keep the quotes so your shell treats the entire link as one argument.

```sh
yt2srt "https://www.youtube.com/watch?v=iQV9CAJWlVY"
```

The first run downloads [Whisper Small](https://huggingface.co/mlx-community/whisper-small-mlx) (about 0.5 GB). Later runs reuse the cached model.

### Where do the subtitles go?

The `transcripts/` folder always lives next to the original script, even when you run the command from another directory. The script converts video titles to `snake_case`. Here's the result for *My First Talk*.

```text
yt2srt/
├── yt2srt
└── transcripts/
    └── my_first_talk/
        └── transcript.srt
```

If you transcribe the same video again, the script reuses the file when the text and timestamps match. If the folder name is taken and the transcript differs, it creates `my_first_talk_2/`.

## How to tweak this project for your own uses

Edit the [yt2srt script](./yt2srt) directly. For example, if you only transcribe Russian videos, add `--language ru` to the `mlx_whisper` command. The symlink picks up your changes immediately.

## Find a bug?

* [Open an issue](https://github.com/TheKiryuKha/yt2srt/issues) with the command you ran and the error message.
* Submit a pull request, preferably following [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
* Or message me on Telegram [@mr_TheKiryuKha](https://t.me/mr_TheKiryuKha).

## Like this project?

Give it a star on GitHub. I'll get my own coffee ☕
