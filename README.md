# Fernando Silva da Luz

**Senior Software Engineer, applied AI** · Montréal, Canada · 16 years in technology, 12 as a software developer  
[LinkedIn](https://www.linkedin.com/in/fernandosilvadaluz/) · [Email](mailto:fernandosilvadaluz@gmail.com)

I build production **applied AI systems**, **on-premise local LLM infrastructure**, and **performance-critical C++17 & Python software** across regulated medical devices and consumer products.

---

### Highlights

- **On-Premise Enterprise AI (Zimmer Biomet · Senior Software Developer, 2023 to present):** Initiated and stood up internal local AI infrastructure on **NVIDIA DGX Spark** under medical-device data governance (admin control plane, API key/access isolation, supervision workflows). Also develop C++17/Qt 5/6 surgical-robotics imaging software, medical segmentation inference backend integration, and GitLab CI automation.
- **Production LLM Voice Agent (Prologue AI · Senior Software Developer, 2022 to 2023):** Architected and shipped **CrimeTrip**'s end-to-end real-time LLM voice interrogation pipeline (STT → OpenAI API with persona context → ElevenLabs TTS) over FastAPI, Azure Functions, and PlayFab with pre-request rules, approve/reject output validation, retry/stop limits after live token spikes, and post-launch cost/latency monitoring.
- **Production Computer Vision (BairesDev · Software Engineer, CV, 2020 to 2021):** Built Python CV pipelines (Detectron2, OpenCV, TensorFlow) combining 2D detections, 3D point clouds, and camera geometry for facade window measurement, plus capture-quality gates and a bridge between Unity and React Native.
- **Rapid Prototyping & Leadership:** Technical Lead for multi-month client projects at RSTcom (2018 to 2019); **7 hackathon podium finishes** (four 1st places, including EIT Digital DeepHack in Italy, FIESP Digital Government, VISA Agitech, and Campus Party HackaEngage).

---

### Upstream Contribution

- [**omacom/omarchy-pkgs #2090**](https://github.com/omacom/omarchy-pkgs/pull/2090) (merged November 2026): traced a stability failure on NVIDIA GB10 desktops (ASUS Ascent GX10, DGX Spark class) to a kernel DVFSRC write, reproduced it in 7 of 7 boots, and upstreamed the fix to the Omarchy Linux kernel package.

### What I Run

- An open-weight 35B LLM served with vLLM behind `llama-swap` on a 128 GB NVIDIA GB10 desktop (141 tokens/s on code, single stream), with a priority guard that keeps LLM requests ahead of image workloads.

---

### Featured Open-Source AI Projects

| Project | Focus | Stack |
|---|---|---|
| [**ai-pulse**](https://github.com/FernandoSLuz/ai-pulse) | Local LLM desktop runtime & model radar with supervised background service, health endpoints, and deterministic fallback | TypeScript, Node.js, Electron, `llama.cpp` (GGUF), SQLite |
| [**agentfare**](https://github.com/FernandoSLuz/agentfare) | Local-first cost router and session log analyzer for AI coding agents (Claude Code, Codex CLI, Gemini CLI) | Python, CLI, rule-based routing |

---

### Core Stack

- **AI & LLM Systems:** Voice Agents (STT, LLM, TTS), OpenAI API, ElevenLabs, Guardrails and Output Validation, Cost and Latency Monitoring, Local LLM Serving (vLLM, `llama.cpp`, `llama-swap`, GGUF)
- **Computer Vision & ML:** Detectron2, OpenCV, TensorFlow, VTK, ITK, 2D/3D Point-Cloud Geometry
- **Backend & Systems:** Python, FastAPI, TypeScript, Node.js, C++17, C#, Qt 5/6, REST, WebSockets, Azure Functions, SQLite, CMake, Conan, Linux (Arch, x86-64 and aarch64), GitLab CI, GitHub Actions
