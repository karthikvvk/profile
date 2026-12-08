# Portfolio Projects: AI Context Document

> [!NOTE]
> This document serves as a comprehensive knowledge base summarizing Karthik Venkatasubramanian's portfolio projects. It is designed to be injected into an AI's context window to provide a deep understanding of the projects, their technical stacks, and their underlying architectures.

---

## 1. MedCare AI (Supply Chain Control Tower)

**Description:** A production-grade pharmaceutical demand sensing, forecasting, and replenishment optimization platform. It prevents critical medicine stock-outs and expiry-driven wastage (using a FEFO rebalancing engine) across Distribution Centers.
**Architecture:** Combines an ML forecasting model for near-term demand sensing with deterministic business rules for safety stock boundaries, ROP limits, and inter-DC rebalancing.
**Empirical Tech Stack:**

- **Core:** Python, FastAPI, SQLite, SQLAlchemy
- **Machine Learning:** XGBoost (Demand Sensing), LLM Integration
- **Frontend/UI:** Streamlit
- **Other Concepts:** Open Source Contribution

## 2. GalleryClassifier

**Description:** An end-to-end, AI-powered image classification and gallery organization system. It automatically scans, categorizes, and organizes cluttered collections of images into four core buckets (Photos, Memes, Screenshots, Wallpapers).
**Architecture:** Built around a fine-tuned EfficientNet-B0 model trained in PyTorch and exported to ONNX for ultra-lightweight CPU inference dynamically batched without needing PyTorch in production. Features dual frontends: a Flutter Desktop app and a Web SPA.
**Empirical Tech Stack:**

- **Core:** Python, FastAPI, Linux Systems
- **Machine Learning:** PyTorch, ONNX
- **Frontend/UI:** Flutter

## 3. Multi-Lang-Transcriber

**Description:** A modular system for multilingual video translation. It extracts audio/frames, uses RAG-enhanced Whisper STT (Speech-to-Text) with visual context, refines the transcription via LLM, translates the text, and reconstructs a dubbed video.
**Architecture:** Exposes pipelines via FastAPI. Supports both local CPU execution and Google Colab GPU acceleration.
**Empirical Tech Stack:**

- **Core:** Python, FastAPI, Flask, Linux Systems
- **AI/ML Pipelines:** PyTorch, RAG (Retrieval-Augmented Generation), LLM Integration

## 4. TRACE

**Description:** An offline-first browser productivity agent that silently watches browser activity, infers intent, and surfaces pending task reminders contextually.
**Architecture:** Consists of a Chrome MV3 extension working alongside a local FastAPI backend. All data lives on the host machine using SQLite with PII (Personally Identifiable Information) stripping baked in from day one. Integrates with modern inference backends.
**Empirical Tech Stack:**

- **Core:** Python, FastAPI, SQLite, Linux Systems
- **AI/Agents:** MCP (Model Context Protocol), LLM Integration, PyTorch
- **Other Concepts:** Cloud Architecture, Open Source Contribution

## 5. LANFXplorer

**Description:** A fast, local peer-to-peer (P2P) file-sharing application designed to work seamlessly across LAN and WIFI networks.
**Architecture:** Leverages the modern UDP-based QUIC protocol for low-latency, multiplexed transport streams over a decentralized P2P design.
**Empirical Tech Stack:**

- **Core:** QUIC Protocol, P2P Networking, Linux Systems
- **Frameworks:** Flask, Flutter, Streamlit

## 6. GPSTracker

**Description:** A mobile GPS tracking application that accesses device location via the Fused-Location method and streams it securely to family members over the internet.
**Architecture:** Uses a Flask backend combined with real-time bidirectional event streaming to push live coordinate updates.
**Empirical Tech Stack:**

- **Core:** Python, Flask, SQLite, Linux Systems
- **Real-time:** Socket.IO
- **Mobile/Client:** Flutter
- **Networking:** P2P Networking

## 7. WorkspaceTreeMaker

**Description:** A developer CLI tool that analyzes Python projects and generates a hierarchical ASCII tree of function calls to map out project execution flow.
**Architecture:** Uses Python's AST (Abstract Syntax Tree) module to parse `.py` files, track function calls, identify entry points, and detect unused functions, all while strictly respecting `.gitignore` patterns.
**Empirical Tech Stack:**

- **Core:** Python CLI, Linux Systems
