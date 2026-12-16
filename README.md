# Fernando Silva da Luz

**Senior Software Engineer · Applied AI · Montréal, Canada**

I build voice agents and the systems that keep them reliable. I shipped a voice interaction system on iOS and Android. My open-source work tackles problems that come up when running agents, from a diagnostic check that switches models to a price change that alters yesterday’s bill.

[Portfolio](https://fernandosluz.github.io/) · [Applied AI résumé (PDF)](https://fernandosluz.github.io/assets/resumes/Fernando_Silva_da_Luz_SoftwareDev_EN.pdf) · [LinkedIn](https://www.linkedin.com/in/fernandosilvadaluz/) · [Email](mailto:fernandosilvadaluz@gmail.com)

## Selected engineering work

- **[Voice AI in a shipped product](https://www.beyondgames.biz/38370/prologue-xr-used-conversational-ai-tech-to-create-the-heist-of-the-century-game/)** · I built CrimeTrip’s voice backend with FastAPI and Azure Functions. Players could question a character out loud. I connected speech recognition, the OpenAI API and 15 voice profiles, then added output checks and retry limits after a spike in token use. The app reached 10,000+ installs.
- **[A diagnostic check that switched models](https://github.com/NousResearch/hermes-agent/pull/165672#issuecomment-7533973578)** · I reproduced a model switch on a live llama-swap server and proposed a regression test. [The Hermes PR author fixed the lookup and added a test.](https://github.com/NousResearch/hermes-agent/pull/165672#issuecomment-7612748607)
- **[A kernel fix for NVIDIA GB10](https://github.com/omacom/omarchy-pkgs/pull/2090)** · I reproduced a stability problem on seven consecutive boots, isolated a kernel write and contributed the fix to Omarchy’s kernel package. I also run local inference with vLLM and llama-swap.

## Try my tools

<p>
  <a href="https://github.com/FernandoSLuz/agentfare#try-it-in-10-seconds"><img src=".github/agentfare.png" width="49%" alt="AgentFare. Try the cost analysis demo with synthetic coding sessions."></a>
  <a href="https://github.com/FernandoSLuz/ai-pulse"><img src=".github/ai-pulse.png" width="49%" alt="AI Pulse. Compare model benchmarks and read AI news on desktop and Android."></a>
</p>

**[AgentFare](https://github.com/FernandoSLuz/agentfare#try-it-in-10-seconds)** estimates the cost of Claude Code, Codex CLI and Gemini CLI sessions. Try the demo with synthetic logs, or see [how I kept price changes from rewriting historical estimates](https://github.com/FernandoSLuz/agentfare/pull/19).

**[AI Pulse](https://github.com/FernandoSLuz/ai-pulse)** compares model results on the same task. Its [benchmark checks](https://github.com/FernandoSLuz/ai-pulse/blob/main/docs/RELIABILITY.md) distinguish missing scores from measured zeros and keep incomplete rows out of the primary ranking.

## Computer vision and interactive products

I’ve combined 2D detections, point clouds and camera geometry to measure windows on building façades. I also build Unity tools, games and interactive products in C#.

<p>
  <a href="https://github.com/FernandoSLuz/BranchWeaver-Docs"><img src=".github/branchweaver.png" width="49%" alt="BranchWeaver. Learn how to build branching route maps in Unity."></a>
  <a href="https://github.com/FernandoSLuz/TurnGauge-Docs"><img src=".github/tempoforge.png" width="49%" alt="TempoForge. Learn how to replay and inspect turn-based battles in Unity."></a>
</p>

- Follow the guides to [save a route in BranchWeaver](https://fernandosluz.github.io/BranchWeaver-Docs/tutorials/create-a-playable-map/#starter-runtime-video) or [replay a battle in TempoForge](https://fernandosluz.github.io/TurnGauge-Docs/tutorials/first-battle/).
- Explore [Lighthouse](https://github.com/FernandoSLuz/match3), a Unity sample with source code, or [browse my projects and awards](https://fernandosluz.github.io/#awards).

<a href="https://buymeacoffee.com/fernandosluz"><img src=".github/buy-me-a-coffee.png" alt="Buy Me a Coffee to support my open-source work" width="154"></a>
