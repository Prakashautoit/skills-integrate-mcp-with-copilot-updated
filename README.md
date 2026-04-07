# 🌍 Memory Match Arena

**A web-based Memory Match card game featuring countries and flags**

## Quick Start

```bash
cd Gaming
npm install
npm start
```

Game available at: **http://127.0.0.1:8080**

## About

Memory Match Arena is a fully-featured card-matching memory game built with vanilla JavaScript (ES6+), featuring:

- 🎮 **3 Difficulty Levels**: 4×4 (8 pairs), 6×6 (18 pairs), 8×8 (32 pairs)
- ⏱️ **Real-time Timer**: Track your performance
- 🏆 **Scoring System**: Dynamic scoring with S-D rating system
- 📊 **Leaderboard**: Persistent high score tracking
- 🎨 **32 Countries**: Complete flag emoji dataset
- 📱 **Mobile Responsive**: Works on all devices
- ✨ **Smooth Animations**: Flip, match, and celebration effects

## Architecture

**Clean Code Principles** with no external dependencies:
- Pure game logic separated from UI (lib → view → features)
- Observer pattern for event-driven design
- ES6 modules for code organization
- localStorage for data persistence

## Browse the Code

```
Gaming/src/
├── lib/              # Core game logic
├── view/             # UI controllers
├── features/         # Reusable features
├── data/             # Game assets
└── [HTML/CSS/JS]     # Main files
```

## Workspace Structure

- **Gaming/** - Memory Match Arena application
- **.vscode/launch.json** - Debug configuration

---

**Status**: ✅ Production Ready  
**Play Now**: http://127.0.0.1:8080

