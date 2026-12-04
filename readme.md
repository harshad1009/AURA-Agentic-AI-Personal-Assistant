# AURA – Agentic AI Personal Assistant

**An AI-powered personal desktop assistant with Voice Interaction, Memory, and Automation.**

AURA is a Python-based AI personal assistant designed to make everyday computer interactions easier through natural voice commands, AI-powered conversations, memory, and desktop automation.

## Overview

AURA aims to provide a more natural way to interact with a computer. Instead of manually performing every task, users can communicate with the assistant using voice and access supported actions through an integrated desktop interface.

## Key Features

- **AI Conversation:** AI-powered interaction using Google's Gemini API.
- **Voice Interaction:** Microphone and audio processing support.
- **Desktop Interface:** Interactive desktop UI built with PyQt6.
- **Memory Management:** Stores and retrieves supported memory and session information.
- **Wake Word Support:** Wake-word detection functionality.
- **Action System:** Modular actions for supported computer and application operations.
- **Browser Actions:** Browser-related automation capabilities.
- **Provider Support:** Modular architecture for AI, speech-to-text, and text-to-speech providers.
- **Optional Dashboard:** Dashboard components for additional interaction and management.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| PyQt6 | Desktop user interface |
| Google Gemini API | AI interaction |
| NumPy | Audio data processing |
| SoundDevice | Audio input and output |
| AsyncIO | Asynchronous operations |
| JSON | Configuration and data storage |
| FastAPI | Optional dashboard backend |

## Project Structure

```text
AURA/
├── actions/       # Modular assistant actions
├── config/        # Application configuration
├── core/          # AI, audio, avatar and core logic
├── dashboard/     # Optional dashboard
├── memory/        # Memory management
├── plugins/       # Plugin extensions
├── providers/     # AI and voice providers
├── main.py        # Application entry point
├── ui.py          # Desktop interface
├── setup.py       # Setup configuration
├── requirements.txt
└── readme.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/harshad1009/AURA-Agentic-AI-Personal-Assistant.git
```

### 2. Open the project folder

```bash
cd AURA-Agentic-AI-Personal-Assistant
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

Windows:

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure API credentials

Configure your Gemini API key using the project's local configuration format.

**Important:** Never upload API keys, passwords, or private credentials to GitHub.

### 7. Run AURA

```bash
python main.py
```

## Project Goal

The goal of AURA is to explore how Agentic AI can make computer interaction more accessible, intelligent, and efficient through voice-based interaction, memory, and automation.


## System Architecture

AURA follows a modular architecture where voice input is processed, interpreted by the AI engine, and connected to supported actions.

```mermaid
flowchart TD
    A[User Voice Input] --> B[Audio Processing]
    B --> C[Wake Word Detection]
    C --> D[AURA Core]
    D --> E[Gemini AI]
    E --> F[Action Selection]
    F --> G[Action Modules]
    G --> H[Memory Management]
    G --> I[Desktop / Browser Actions]
    H --> J[Response Generation]
    I --> J
    J --> K[Voice / UI Response]
```


## Future Scope

- Advanced multi-agent architecture
- Improved offline AI capabilities
- Multilingual voice interaction
- Advanced long-term memory
- AI-powered calling assistant
- Multi-computer automation
- Enhanced screen understanding

## 🎥 AURA Project Demo

Watch the complete AURA Assistant Demo:

[▶ Watch AURA Demo Video](https://drive.google.com/drive/folders/1dxLAMtsujh6Gj4QkeIUcJKakgNCBBNA0?usp=sharing)

## Author

**Harshad Jadhav**

GitHub: https://github.com/harshad1009

---

*Built as an AI-focused project exploring personal assistance, voice interaction, and desktop automation.*