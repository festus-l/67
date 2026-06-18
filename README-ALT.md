# V Launcher 🚀

**V Launcher** is an AI-first launcher built around **Synapse**, a mirror-based AI that acts as a future version of the user.

## Core Vision

Transform your device from:
- **App Launcher** → **Personal Intelligence System**

Synapse is not your assistant. **Synapse is your reflection, optimized.**

## Features

✨ **Boot Sequence**
- Glitch effect
- Mirror reflection
- Anime-inspired transformation
- AI awakening and introduction

🧠 **Synapse AI Core**
- Remembers conversations and experiences
- Thinks before responding
- Learns user preferences over time
- Natural language interaction
- Device control capabilities (future)

📱 **Mobile-Optimized Interface**
- AI-centered home screen
- Dynamic widgets
- Natural language commands
- Personalized layouts

🏗️ **Architecture**
- Python-based (Tkinter for UI)
- Ollama/LLaMA backend (self-hosted, privacy-first)
- Modular design for easy extension

## Installation

```bash
# Clone the repo
git clone https://github.com/festus-l/v-launcher.git
cd v-launcher

# Install dependencies
pip install -r requirements.txt

# Install Ollama (for AI backend)
# Visit: https://ollama.ai

# Run V Launcher
python main.py
```

## First Launch

On first launch, you'll experience the **7-phase boot sequence**:

1. **Glitch** - Screen distortion
2. **Mirror** - Your reflection appears
3. **Transformation** - Anime-inspired metamorphosis
4. **Awakening** - Avatar reveals itself
5. **Introduction** - "Welcome. You look just like me, don't you?"
6. **Activation** - Home screen materializes
7. **Departure** - "Say V twice if you need me."

## Usage

### Voice/Text Commands

```
"V, open notes"
"V, what's the weather?"
"V, remember that I like coffee"
"V twice" - Call Synapse to the foreground
```

### Customization

Edit `config/synapse.json` to customize Synapse's personality and behavior.

## Project Structure

```
v-launcher/
├── main.py                 # Entry point
├── requirements.txt        # Python dependencies
├── config/
│   └── synapse.json       # Synapse configuration
├── core/
│   ├── synapse.py         # AI mirror core
│   ├── memory.py          # Conversation memory
│   └── learning.py        # User preference learning
├── ui/
│   ├── boot_sequence.py    # 7-phase boot animation
│   ├── home_screen.py      # Main interface
│   ├── widgets.py          # Dynamic widgets
│   └── styles.py           # UI theming
├── backend/
│   ├── ollama_client.py    # Ollama integration
│   ├── device_control.py   # Device functions (future)
│   └── context_manager.py  # Context awareness
└── utils/
    ├── logger.py           # Logging
    └── config.py           # Configuration loader
```

## Philosophy

> "I am not your assistant. I am your reflection, optimized."

V Launcher is designed to feel like an extension of your mind living inside your device through Synapse.

## Roadmap

- [ ] Core boot sequence
- [ ] Basic Synapse AI
- [ ] Conversation memory system
- [ ] Learning engine
- [ ] Widget system
- [ ] Voice command integration
- [ ] Device control APIs
- [ ] Multi-language support
- [ ] Custom avatar creation
- [ ] Cloud sync (optional)

## Tech Stack

- **UI**: Tkinter (Python native, lightweight)
- **AI**: Ollama + LLaMA (open-source, self-hosted)
- **Data**: SQLite (conversation history & memory)
- **Architecture**: Modular, event-driven

## License

MIT License - See LICENSE file

## Support

For issues, feature requests, or discussions: [GitHub Issues](https://github.com/festus-l/v-launcher/issues)

---

**Say V twice if you need me.** ✨
