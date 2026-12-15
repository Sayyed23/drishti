# Project DRISHTI

**iQOO Builders Cup – India Edition 2026** | **Open Innovation Track**

> **Tagline:** *See Beyond What You See.*

---

## 🎯 Overview

**Drishti** is an AI-powered environmental awareness companion that uses a smartphone's camera, microphone, and on-device intelligence to help people understand the world around them.

This is **not another AI chatbot**. Drishti makes the phone understand its physical surroundings and turns that understanding into useful, immediate information.

---

## 📸 Product Vision

### **DRISHTI — Understand your world.**

An intelligent layer between the physical world and human understanding.

| **See** | **Hear** | **Understand** | **Respond** |
|---------|----------|----------------|-------------|
| Understand visual surroundings | Understand relevant environmental sounds | Combine AI insights and context | Give useful voice and visual feedback |

---

## 🚀 Core Features

### MVP Features (Build First)

| # | Feature | Description |
|---|---------|-------------|
| **MVP 01** | **Live World Scanner** | Detect objects, people, vehicles, signs, furniture and other surroundings. Example: *"There is a bicycle beside a parked car, and a pedestrian crossing ahead."* |
| **MVP 02** | **Contextual Text Intelligence** | Read signs, notices, labels and instructions using OCR. Example: Scan a warning sign and receive a simple explanation. |
| **MVP 03** | **Ask Your Surroundings** | Ask natural questions about what the camera sees. Examples: *"What is this machine?"*, *"What is happening here?"*, *"Explain this sign in Hindi."* |
| **MVP 04** | **Sound Intelligence** | Identify selected environmental sound categories (alarms, sirens, horns, barking). Provide notification and explain likely sound source. *Secondary feature, not a safety guarantee.* |

### Phase 2 Features (Future)

| Feature | Description |
|---------|-------------|
| **Scene Memory** | Save user-approved observations and allow questions about previously scanned scenes. |
| **Multilingual Awareness** | Explain surroundings in English, Hindi and Marathi, with additional Indian languages later. |

---

## 💡 What Makes Drishti Innovative?

### **Context Fusion Engine**

Most basic camera AI applications perform one task at a time:
- Object detection identifies objects
- OCR extracts text
- Speech recognition converts speech into text
- Sound classification identifies audio categories

**Drishti combines these signals to produce a more useful understanding.**

### Example: One Situation, Multiple Signals

Imagine a user points their smartphone at a busy street:

1. **Camera Analysis** → Detects vehicles, pedestrians, road signs, visible obstacles
2. **Text Analysis** → Reads nearby sign and extracts instructions
3. **Audio Analysis** → Identifies possible vehicle horn or other sound category
4. **Context Fusion Engine** → Combines observations, checks for uncertainty/conflicts
5. **AI Response** → *"A pedestrian crossing sign is visible. Several vehicles are approaching, and a horn-like sound was detected."*

**The difference:** Drishti gives a *contextual explanation* rather than a list of detected objects.

---

## 🏗️ Technical Architecture

### Mobile-First Hybrid Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Android Application                       │
│  Camera • Microphone • Voice • Sensors                      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              On-Device Perception Layer                      │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌────────┐ │
│  │   Object    │ │    OCR      │ │   Sound     │ │ Speech │ │
│  │  Detection  │ │             │ │Classification│ │ Recog. │ │
│  │ YOLO/TFLite │ │ ML Kit Text │ │  YAMNet/    │ │Android │ │
│  │             │ │ Recognition │ │   TFLite    │ │ Speech │ │
│  └─────────────┘ └─────────────┘ └─────────────┘ └────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   Context Fusion Engine                      │
│  Object + Text + Audio + User Question + Confidence         │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┴───────────────┐
              ▼                               ▼
┌─────────────────────────┐   ┌─────────────────────────┐
│       Local AI          │   │       Cloud AI          │
│  Fast detection &       │   │  Detailed explanations  │
│  basic responses        │   │  when needed            │
└─────────────────────────┘   └─────────────────────────┘
              │                               │
              └───────────────┬───────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   User Experience Layer                      │
│  Voice Response • Visual Overlay • Notifications • History  │
└─────────────────────────────────────────────────────────────┘
```

### Recommended Development Stack

| Layer | Technology |
|-------|------------|
| **Mobile** | Kotlin + Jetpack Compose |
| **Camera** | CameraX |
| **Object Detection** | YOLO11n / TFLite |
| **OCR** | ML Kit Text Recognition |
| **Sound Classification** | YAMNet / TFLite |
| **Speech Recognition** | Android Speech APIs |
| **Local AI** | Quantized compatible open-source model |
| **Cloud Reasoning** | Gemini API or equivalent |
| **Backend** | Python + FastAPI |
| **Storage** | Room Database |

### Key Engineering Decision

> **Don't send every camera frame to a cloud model.** Run detection locally, process selected frames, and send only user-approved information to cloud AI. This reduces latency, data usage, and privacy risks.

---

## 🎯 MVP Scope (Solo Development)

| Feature | Prototype Requirement | Priority |
|---------|----------------------|----------|
| Live Camera Scanning | Detect 5–8 object categories | **Essential** |
| Scene Understanding | Generate useful scene descriptions | **Essential** |
| Ask Drishti | Voice/text questions about scanned scene | **Essential** |
| OCR Intelligence | Read and explain visible text | **Essential** |
| Voice Responses | Speak answers in English/Hindi | **Essential** |
| Sound Recognition | Detect 3–5 sound categories | Stretch |
| Scene Memory | Save previous observations | Later |
| GPS Awareness | Add location context with permission | Later |

---

## 📱 Three Main Screens

### Screen 1 – Home
Main actions: **Scan Surroundings**, **Ask Drishti**, **Sound Detection**, **Recent Scans**

### Screen 2 – Live Intelligence
Camera preview with object labels, confidence scores, OCR results, and clear scan control

### Screen 3 – AI Understanding
Display scene summary, detected evidence, explanations, and voice playback

---

## ⭐ The "Ask the World" Feature

The feature that can make judges remember you:

Instead of asking users to take a photo and then type a prompt, Drishti lets them **ask questions while pointing the camera**.

```
User: "What is that?"
Drishti: "That's a fire extinguisher. It is used to control small fires."

User: "What does the label say?"
Drishti: "The label indicates this extinguisher is intended for specific fire classes. Let me read the full instructions."

User: "Explain in Marathi."
Drishti: [Gives Marathi explanation]
```

This creates a compelling live demonstration showing camera, voice, AI reasoning, and multilingual intelligence working together.

---

## 🏆 Competition Strategy

### iQOO Builders Cup Evaluation Stages

| Stage | Evaluation Criteria |
|-------|---------------------|
| **Round 1 – Idea** | Innovation, mobile relevance, feasibility, real-world impact |
| **Round 2 – Prototype** | Technical merit 35%, Innovation 20%, Business viability 20%, Phone readiness 15%, Presentation 10% |
| **Final** | Working solution 30%, AI & phone usage 20%, HackTracker 10%, Innovation 15%, Business viability 15%, Pitch 10% |

### Competitive Advantages

- ✅ **Local-first AI**: Object detection and OCR without constant internet
- ✅ **Multimodal intelligence**: Combine visual and audio evidence
- ✅ **Natural interaction**: Speak to the environment instead of navigating menus
- ✅ **Privacy**: Process locally wherever possible; ask before uploading
- ✅ **Measurable performance**: Show detection latency, confidence, offline functionality

> The official rules permit AI running on-device, in the cloud, or hybrid, provided the phone remains central. They encourage local and open-source models.

---

## 🗓️ Development Roadmap

| Stage | Focus |
|-------|-------|
| **Stage 1** | Android foundation: app, camera preview, permissions, home screen |
| **Stage 2** | Computer vision: integrate object detection and OCR, display results |
| **Stage 3** | Context Fusion: combine detections and OCR into structured scene description |
| **Stage 4** | Ask Drishti: add voice input, contextual questions, AI-generated answers |
| **Stage 5** | Mobile optimization: test offline operation, memory, battery, latency, camera performance |
| **Stage 6** | Final demonstration: prepare repeatable demo with real-world objects, signs, environmental scenes |

---

## 💼 Business Potential

### Target Users
- Everyday smartphone users
- Travellers exploring unfamiliar locations
- Students learning about physical objects and environments
- Workers who need to understand unfamiliar equipment
- People who benefit from multilingual environmental explanations

### Potential Business Models

| Model | Offering |
|-------|----------|
| **Free** | Basic scanning, OCR, and object detection |
| **Premium** | Advanced AI explanations and scene history |
| **Business** | Industry-specific environmental intelligence |
| **API** | Scene understanding capabilities for other apps |

> **Hackathon focus:** Keep prototype free and demonstrate value rather than monetization.

---

## ⚠️ Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Incorrect AI answers | Show evidence and uncertainty; never present guesses as facts |
| Distance estimation | Don't claim precise distance from single camera frame |
| Battery consumption | Use controlled frame sampling rather than continuous heavy inference |
| Internet dependency | Keep essential perception functions offline |
| Privacy | No background recording or automatic cloud uploads |
| Scope creep | Don't attempt navigation, emergency detection, complete environmental monitoring in v1 |

---

## 🎤 The Final Pitch

### **DRISHTI — The world has information. Your phone should help you understand it.**

**30-Second Pitch:**

> *"Every day, we see hundreds of things, hear countless sounds and encounter information we don't fully understand.*
>
> *Today, AI assistants wait for us to type questions, upload images or explain situations.*
>
> *We are building Drishti, an AI-powered environmental awareness companion that allows people to interact with the physical world naturally.*
>
> *Using smartphone cameras, microphones and on-device AI, Drishti sees, hears and understands its surroundings, then explains what matters in a language people understand.*
>
> *We aren't building another chatbot. We're making the physical world understandable through your smartphone."*

---

## 📋 Project Decision Summary

| Decision | Final Choice |
|----------|--------------|
| **Competition** | iQOO Builders Cup |
| **Track** | Open Innovation |
| **Category** | Multimodal AI |
| **Primary Technology** | Computer Vision |
| **AI Approach** | On-device + Cloud (Hybrid) |
| **Platform** | Android |
| **Target Audience** | Everyone |
| **Development** | Solo |
| **Core Differentiator** | Context Fusion Engine |
| **Launch Languages** | English, Hindi, Marathi |

---

## 🔗 Official Competition Resources

- [iQOO Builders Cup Website](https://iqoobuilderscup.reskilll.com/)
- [Competition Terms and Rules](https://iqoobuilderscup.reskilll.com/terms/)

> **Important Dates:**
> - Idea Submission Deadline: **December 15, 2026, 11:59 PM IST**
> - Finals: **December 26–27, 2026** (Finalists build on iQOO 16)

---

## 🛠️ Getting Started

*This repository is in early development. Setup instructions will be added as the project progresses.*

### Planned Structure
```
drishti/
├── app/                    # Android app (Kotlin + Jetpack Compose)
├── backend/                # Python FastAPI backend
├── models/                 # TFLite models (YOLO, YAMNet)
├── docs/                   # Documentation
└── README.md
```

---

## 📄 License

This project is developed for the iQOO Builders Cup 2026. License TBD.

---

## 🤝 Contributing

This is a solo hackathon project. For questions or suggestions, please open an issue.

---

**Built with ❤️ for iQOO Builders Cup 2026**