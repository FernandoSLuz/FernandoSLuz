# Fernando Silva da Luz

**Senior Software Engineer · Applied AI · Montréal, Canada**

I build software for medical imaging, local AI systems and games. I work mostly in C++, Python and TypeScript. Here you can try my open-source tools, explore Unity projects and see how I use models on local hardware.

**[Portfolio and résumés](https://fernandosluz.github.io/)** · [LinkedIn](https://www.linkedin.com/in/fernandosilvadaluz/) · [Email](mailto:fernandosilvadaluz@gmail.com)

<a href="https://buymeacoffee.com/fernandosluz"><img src=".github/buy-me-a-coffee.png" alt="Buy Me a Coffee to support my open-source work" width="154" align="middle"></a>

## Explore my projects

<p>
  <a href="https://github.com/FernandoSLuz/ai-pulse"><img src=".github/ai-pulse.png" width="49%" alt="AI Pulse. Compare model benchmarks and read AI news on desktop and Android."></a>
  <a href="https://github.com/FernandoSLuz/agentfare"><img src=".github/agentfare.png" width="49%" alt="AgentFare. Estimate coding costs from local logs. The terminal shows synthetic sessions."></a>
</p>
<p>
  <a href="https://github.com/FernandoSLuz/BranchWeaver-Docs"><img src=".github/branchweaver.png" width="49%" alt="BranchWeaver. Learn how to build branching route maps in Unity."></a>
  <a href="https://github.com/FernandoSLuz/TurnGauge-Docs"><img src=".github/tempoforge.png" width="49%" alt="TempoForge. Learn how to replay and inspect turn-based battles in Unity."></a>
</p>

- **[AI Pulse](https://github.com/FernandoSLuz/ai-pulse)** brings news, creators and model evaluations into one local dashboard. Try comparing two models on the same task.
- **[AgentFare](https://github.com/FernandoSLuz/agentfare)** estimates the cost of Claude Code, Codex CLI and Gemini CLI sessions. Run the demo with invented logs to see how it works.
- **Unity guides** show how to [save a route in BranchWeaver](https://fernandosluz.github.io/BranchWeaver-Docs/tutorials/create-a-playable-map/#starter-runtime-video) and [replay a battle in TempoForge](https://fernandosluz.github.io/TurnGauge-Docs/tutorials/first-battle/). Each guide covers a separate Unity package.
- **[Lighthouse](https://github.com/FernandoSLuz/match3)** is a Unity sample with source code. Follow a tile swap through two cascades and into a tower defense prototype.

## Engineering work

- **Medical imaging and local AI · Zimmer Biomet, since 2023** — I develop C++17 and Qt imaging applications for surgical robotics, integrate segmentation inference and automate builds in GitLab CI. I also set up local model serving on NVIDIA DGX Spark with access controls and supervision workflows.
- **Voice interactions · Prologue AI, 2022–2023** — I built the real-time interrogation pipeline for CrimeTrip, connecting speech recognition, the OpenAI API and ElevenLabs speech synthesis with FastAPI, Azure Functions and PlayFab. I added validation, retry limits and cost monitoring after seeing token use spike in live sessions.
- **Computer vision · BairesDev, 2020–2021** — I combined 2D detections, point clouds and camera geometry to measure windows on building façades. I also worked on capture-quality checks and a Unity bridge for React Native.
- **Technical leadership** — I led client projects at RSTcom from 2018 to 2019. My teams earned seven hackathon podium finishes, including four first places. [See the projects and awards](https://fernandosluz.github.io/#awards).

## Local AI and open source

I run a 35B open-weight language model on a 128 GB NVIDIA GB10 desktop with vLLM and `llama-swap`. I measured 141 tokens per second on a single code-generation stream on this machine. A priority check keeps language requests available when an image workload would compete for memory.

I traced a stability issue on GB10 desktops to a kernel DVFSRC write after reproducing it on seven consecutive boots. [The Omarchy kernel packaging fix](https://github.com/omacom/omarchy-pkgs/pull/2090) was merged in November 2026.

## Tools I use

- **AI and computer vision** · vLLM, llama.cpp, OpenCV, TensorFlow, VTK, ITK
- **Applications and services** · C++, Qt, Python, FastAPI, TypeScript, Node.js, C#, Unity, SQLite
- **Build and delivery** · Linux, CMake, Conan, GitLab CI, GitHub Actions
