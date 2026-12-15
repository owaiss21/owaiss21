<img align="right" src="https://visitor-badge.laobi.icu/badge?page_id=owaiss21.owaiss21" alt="Profile views" />
<br clear="all">

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=32&duration=3000&pause=1000&color=2F81F7&center=true&vCenter=true&width=650&height=60&lines=Muhammad+Owais+Mahmood;Machine+Learning+Engineer;Vision+%C2%B7+Speech+%C2%B7+LLMs" alt="Typing SVG" />

<sub>Ever since I was young, I wanted to transform unstructured data into actionable business insights to maximize shareholder value.</sub>

</div>

### Hey, I'm Owais 👋

I'm an ML engineer who builds things that have to work outside a notebook: on a Jetson bolted into a vehicle, inside a sub-second latency budget, or on a server that isn't allowed to touch the internet. Most of my work sits where computer vision, speech and LLMs overlap.

Lately that's been real-time road-safety perception on edge devices, a multilingual interview avatar that runs fully on-prem and still answers in under half a second, and reducing demographic bias in face recognition. Training is the fun part, but I care just as much about profiling, quantizing and convincing a model to run fast on hardware that never asked for it.

### Featured Projects

| Project | What it does |
| --- | --- |
| [**labelagent-studio**](https://github.com/owaiss21/labelagent-studio) | One sentence in, labelled dataset and trained detector out. **200 raw images → YOLO detector in ~4.5 min** on one GPU. The desktop app is **34 MB vs 445 MB** for the tool it replaces, with ~35% less RAM.<br><sub>SAM 2, YOLO, VLM, ONNX Runtime, Rust</sub> |
| [**prompt-injection-monitor**](https://github.com/owaiss21/prompt-injection-monitor) | Can someone hijack an AI agent just by saying instructions out loud in a meeting? Yes, half the time. A layered local monitor cuts attack success **from 25/50 to 1/50**.<br><sub>vLLM, local LLM judge, classifiers</sub> |
| [**clef-retail-review**](https://github.com/owaiss21/clef-retail-review) | Watches store CCTV and says *what* happened and *when*, with no training at all. On a real theft clip the flag stays at 2% until the theft starts, then climbs to 59%.<br><sub>Vision-language model, video</sub> |
| [**jev-xray**](https://github.com/owaiss21/jev-xray) | An X-ray for decision models. It caught a model ignoring a 14-day refund cutoff (still offering credit at day 40), and showed that swapping a candidate's name moves a hiring decision by under 4 points.<br><sub>Explainability, counterfactuals</sub> |
| [**voicecall-agent**](https://github.com/owaiss21/voicecall-agent) | Call a real phone number, talk normally, and a validated patient record lands in the database. One service layer for voice and REST, 91 tests.<br><sub>Vapi, FastAPI, SQLAlchemy</sub> |
| [**vyral.ai**](https://github.com/owaiss21/vyral.ai) | Turns long-form video into short clips: Whisper transcribes, one LLM fixes the captions, another picks the moments worth keeping, FFmpeg cuts them.<br><sub>Whisper, GPT-4o, FFmpeg</sub> |

### Open Source

Small fixes to libraries I use every day, mostly bugs I ran into myself.

**Merged**
- [opencv/opencv #30761](https://github.com/opencv/opencv/pull/30761) — `IMREAD_REDUCED_*` no longer crashes on images smaller than the scale factor
- [opencv/opencv #31006](https://github.com/opencv/opencv/pull/31006) — FFmpeg seeking back to the start of MPEG-TS files with B-frames now lands on the right frame (also ported to 5.x in [#31664](https://github.com/opencv/opencv/pull/31664))
- [roboflow/supervision #3161](https://github.com/roboflow/supervision/pull/3161) — `VideoSink` now raises on a frame size mismatch instead of silently dropping frames
- [roboflow/supervision #3069](https://github.com/roboflow/supervision/pull/3069) — Pascal VOC class ids follow sorted names, so they no longer depend on file order
- [roboflow/supervision #2954](https://github.com/roboflow/supervision/pull/2954) — normalized confusion matrix plots now normalize by true class

**In review**
- [huggingface/transformers #50686](https://github.com/huggingface/transformers/pull/50686) — Whisper token timestamps changing with batch size
- [NVIDIA-NeMo/Speech #16839](https://github.com/NVIDIA-NeMo/Speech/pull/16839) — relative audio paths when transcribing from a manifest
- [attendee-labs/attendee #1095](https://github.com/attendee-labs/attendee/pull/1095) — setting the Google Meet caption language without clicking through settings

### Research

**ALEF: An Enhanced Approach to Arabic-English Bilingual Translation**
An mBART-based translation framework refined with LLM post-processing, reaching 38.97 BLEU and beating Google Translate on the benchmark used. Published at ICMLT 2025, indexed in IEEE Xplore.

[Read the paper](https://doi.org/10.1109/ICMLT65785.2025.11193298) · [Google Scholar](https://scholar.google.com/citations?hl=en&view_op=list_works&user=OIOW-NkAAAAJ)

### Education

**BS Software Engineering, DHA Suffa University** — University Gold Medal, which I mention as casually as possible.

### Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,opencv,fastapi,docker,git,linux,bash,cpp" />

</div>

<div align="center">
<sub>Python &nbsp;&middot;&nbsp; PyTorch &nbsp;&middot;&nbsp; TensorFlow &nbsp;&middot;&nbsp; OpenCV &nbsp;&middot;&nbsp; TensorRT &nbsp;&middot;&nbsp; ONNX &nbsp;&middot;&nbsp; HuggingFace &nbsp;&middot;&nbsp; LangChain &nbsp;&middot;&nbsp; vLLM &nbsp;&middot;&nbsp; FastAPI &nbsp;&middot;&nbsp; Docker</sub>
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/owaiss21/owaiss21/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owaiss21/owaiss21/output/github-contribution-grid-snake.svg" />
    <img alt="Snake eating my contribution graph" src="https://raw.githubusercontent.com/owaiss21/owaiss21/output/github-contribution-grid-snake.svg" />
  </picture>
  <br>
  <sub>My commits, getting eaten.</sub>
</div>

### Connect

<div align="center">

<a href="mailto:owais.mahmood21@gmail.com"><img src="https://img.shields.io/badge/Email-333333?style=flat-square&logo=gmail&logoColor=white" /></a>
<a href="https://linkedin.com/in/owaiss21"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white" /></a>
<a href="https://scholar.google.com/citations?hl=en&view_op=list_works&user=OIOW-NkAAAAJ"><img src="https://img.shields.io/badge/Google_Scholar-4285F4?style=flat-square&logo=googlescholar&logoColor=white" /></a>

</div>

<div align="center">
<sub>Karachi, Pakistan</sub>
</div>
