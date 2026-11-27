---
title: Deep-Live-Cam, a real-time face-swap tool (reel warns of video-call scams)
summary: A walkthrough of installing the open-source Deep-Live-Cam face-swap tool on Windows, framed as a warning about deepfake scams on video calls; the exact commands are withheld in a DM PDF.
tags: [deepfake, deep-live-cam, face-swap, python, security, scams, onnx]
source_url: https://www.instagram.com/reel/DKPM8s6Sm2I/
author: "@mendy.ai"
posted: 2025-05-29
language: hi
use_when: learning about deepfake and video-call scam risks; evaluating real-time face-swap software; setting up a local AI media tool on Windows
accuracy: mostly-right
reviewed: 2026-11-27
---

## TL;DR
The creator warns that people can be scammed on video calls with live face swaps, then shows the process for running the open-source **Deep-Live-Cam** tool on Windows: install Python and Git, add FFmpeg, clone the repo, download two model files, make a virtual environment, install requirements and run it on CPU or an NVIDIA GPU. Pick a source image, click Live, and the swap appears. Described as educational only.

## Key points
- Stated purpose: awareness of video-call scams, "for educational purposes only"; the creator asks viewers not to misuse it.
- Steps as narrated (commands themselves are not shown or spoken):
  1. Install Python 3.10 from python.org and tick "Add Python to PATH" (on-screen: python.org release 3.10.0 page, 64-bit Windows installer).
  2. Install Git.
  3. In administrator PowerShell, run a command that installs FFmpeg.
  4. Open PowerShell in a drive folder, run the command that clones the repo, then open the folder in the terminal.
  5. Download two model files into the repo's `models` folder (links in the creator's PDF).
  6. Create and activate a virtual environment, then install the requirements.
  7. Run on CPU, or for an NVIDIA GPU install the CUDA Toolkit, uninstall the old ONNX Runtime and install a compatible GPU build.
  8. Run the tool, choose a source image and click "Live".
- A commenter asks what computer specs are needed; no reply.

## Details
**Tools & links mentioned**
- Deep-Live-Cam (GitHub), Python, Git, FFmpeg, CUDA Toolkit, ONNX Runtime

**Caveats**
- Using someone else's face without consent, or to deceive, can be illegal and harmful. The practical takeaway for you is verifying identities on unexpected video calls (a call back on a known number, a shared code word).

## Filled in from research
- Official repo: [hacksider/Deep-Live-Cam](https://github.com/hacksider/deep-live-cam) ("real time face swap and one-click video deepfake with only a single image"). Its README, not the reel, is the source for current steps.
- Newer README lists Python 3.11 minimum (3.11 to 3.14 supported), pip, git, ffmpeg and Visual Studio 2022 runtimes on Windows, so the reel's "Python 3.10" may be outdated; older third-party guides still say 3.10 or 3.11. Sources disagree, so check the live README.
- Needs two models, GFPGANv1.4 and `inswapper_128_fp16.onnx`, placed in the `models/` folder; about 300 MB more downloads on first run. Plain `python run.py` is CPU mode; `--execution-provider cuda` targets NVIDIA. CPU mode is slow and fine for experiments, not live streaming. Source: [setup guide](https://www.j000e.com/AI/How_to_use_Deep_Live_Cam.html), [review](https://themenonlab.blog/blog/deep-live-cam-real-time-face-swap-deepfake).
- Caution: several look-alike forks exist (for example repos named "Deep-Live-Cam_v2.0"); use the official repo only.

## Review 2026-11-27
- Python: the README now says 3.11 is the minimum (onnxruntime dropped 3.10) and 3.14 is recommended; 3.11 to 3.14 supported. The reel's Python 3.10 will not work.
- Models: the two files are now `gfpgan-1024.onnx` and `inswapper_128_fp16.onnx`, linked from the README (Hugging Face, hacksider/deep-live-cam), not GFPGANv1.4.
- NVIDIA GPU: the README pins cuDNN 8.9.7 for CUDA 12.x and `onnxruntime-gpu==1.26.0`, then `python run.py --execution-provider cuda`.
- Repo is active (about 99k stars, last commit Nov 2026), AGPL-3.0. Source: [hacksider/Deep-Live-Cam README](https://github.com/hacksider/Deep-Live-Cam).
