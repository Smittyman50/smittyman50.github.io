---
layout: default
last_updated: 2027-01-01
---

[← Back to Home](./index.md)

# AI & Machine Learning Projects

This section highlights my hands-on work in applied machine learning and model development. My projects focus on practical implementations of deep learning and classical ML techniques, including image-based emotion recognition, text classification, feature engineering, and experiment tracking. Each project emphasizes reproducibility, clear evaluation metrics, and real-world applicability, with complete pipelines, artifacts, and documentation available in the linked repositories.

| Project | Overview | Tech Stack | Repo |
|---------|----------|------------|------|
| **Emotion Recognition (CNN)** | Convolutional neural network trained on labeled facial expressions with reproducible pipeline + artifact management. | TensorFlow, Keras, NumPy, scikit-learn | [GitHub](https://github.com/Smittyman50/Emotion-Recognition-CNN) |
| **Text Emotion Classifier** | Classical ML with TF-IDF + MNB, model promotion using macro-F1 leaderboard. | Python, scikit-learn | [GitHub](https://github.com/Smittyman50/Text-Emotion-NB) |
| **KiCad AI** | Evidence-gated multi-agent pipeline from requirements to reviewed KiCad schematic and placed PCB; LLMs transform, deterministic code verifies and drives KiCad. | Python, PydanticAI, LangGraph, Ollama, MCP, KiCad | [GitHub](https://github.com/Smittyman50/kicad-ai) |
| **Agent HQ** | Self-hosted multi-agent platform with supervisor delegation, crash-safe job queues across worker pools, Kanban standing goals, MCP tools with per-tool approvals, and MQTT-triggered agents for homelab automation. Companion repo for my book <a href="https://www.amazon.com/Leading-Swarm-Manage-Practices-Already-ebook/dp/B0HV168TH3" target="_blank" rel="noopener noreferrer"><em>Leading the Swarm</em></a>. | Python, FastAPI, LangGraph, PydanticAI, Angular, Postgres, Valkey, MQTT, MCP | [GitHub](https://github.com/Smittyman50/agent-hq) |
| **Syrinx** | Self-hosted speech server that runs voice-cloning text-to-speech and live speech-to-text models behind one OpenAI-style streaming API, with on-demand model loading, supervised engine processes, scoped API keys, and a live web dashboard. | Rust, Tokio, Axum, WebSockets, Qwen3-TTS, ZONOS3-Mini, Parakeet, Nemotron ASR | [GitHub](https://github.com/Smittyman50/syrinx) |
| **Starling** | Obsidian plugin for live dictation into notes through a self-hosted speech server such as Syrinx. Words appear as you speak, and an optional LLM titles and cleans up new notes. | TypeScript, Obsidian API, CodeMirror, WebSockets | [GitHub](https://github.com/Smittyman50/starling) |

<div class="page-footer">
  <a class="page-back" href="{{ '/' | relative_url }}">← Back to Home</a>
  <span class="page-updated">
    Last updated: {{ page.last_updated }}
  </span>
</div>