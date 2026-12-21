# CLIPPER Studio for Windows

Turn long videos into short, captioned clips on your own PC.

**[Download CLIPPER-Setup-1.0.0.exe](https://github.com/btdmusic06-ui/CLIPPER-download/releases/latest/download/CLIPPER-Setup-1.0.0.exe)**

## What you need

- Windows 10 or 11, 64-bit
- About 6 GB of free disk space
- An internet connection for the first start
- An NVIDIA graphics card is optional and makes processing faster

## Installing

1. Run the downloaded file. The installer is not code-signed, so Windows may say the publisher is unknown. Choose **More info**, then **Run anyway**, if you trust this download.
2. Open CLIPPER and choose **Download and set up**. It fetches Python, the AI libraries and FFmpeg for your Windows user (about 2 GB). This happens once.
3. Create a local account. It is stored on your PC, not online.

Speech and face models download during your first clip, so that one takes longer.

## Optional: AI moment picking

Install [Ollama](https://ollama.com) and pull a model, for example `ollama pull qwen3.5:4b`. CLIPPER then lets that local AI model choose the moments. Without Ollama it uses a simpler rule-based picker.

## Using other people's videos

Only clip videos you have the right to use.
