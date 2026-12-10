# Faiz Satya

**Embedded systems & applied AI** — firmware that survives real sensors, tools that survive real users.

[English](README.md) · [Bahasa Indonesia](README.id.md) · 📍 Indonesia

<p align="left">
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white">
  <img alt="ESP32" src="https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white">
  <img alt="PlatformIO" src="https://img.shields.io/badge/PlatformIO-F5822A?logo=platformio&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white">
  <img alt="OpenSCAD" src="https://img.shields.io/badge/OpenSCAD-F9D72C?logo=openscad&logoColor=black">
</p>

## About

I build both ends: an ESP32 that reads a noisy sensor and still boots in a classroom, and the Python or TypeScript layer that makes its data useful afterwards. Work starts from a physical constraint — a lamp that must not waste power, a receipt that has to become a database row — and ends with the wiring diagram, the enclosure model, and the reason a threshold sits where it does, committed next to the code.

**Ask me about:** ESP32 firmware, sensor calibration, OCR pipelines, spec-first design.

## Selected work

| Repository | What it does | Stack |
| --- | --- | --- |
| **[smartlux](https://github.com/FlintsXzzz/smartlux)** | Automatic energy-saving lamp for a physics practicum. LDR + PIR trigger, its own power draw measured over INA219, OLED status, local web dashboard over WiFi — shipped with a parametric OpenSCAD enclosure and a UI evaluation harness. | `C++` `ESP32` |
| **[floodalert](https://github.com/FlintsXzzz/floodalert)** | Water-level warning device on a conductivity sensor and a 20×4 LCD. One threshold with hysteresis, plus an optional four-level escalation mode behind a compile flag — the trade-off between "simple demo" and "useful alarm" recorded as an ADR, not left implicit. | `C++` `ESP32` |
| **[AGORA](https://github.com/FlintsXzzz/AGORA)** | Operations system for small businesses: WhatsApp in, OCR on receipts, structured transaction and inventory data out. Built as an MVP to test whether receipt automation earns its integration cost. | `Python` |
| **[eduvibe-hub](https://github.com/FlintsXzzz/eduvibe-hub)** | Student-facing school app, installable as a PWA: coin economy with cafeteria and peer marketplace, mood check-ins and level progress, smart gradebook, digital portfolio, facility booking, biometric attendance. | `React` `Supabase` |
| **[universal-cellular-automata](https://github.com/FlintsXzzz/universal-cellular-automata)** | Cellular automata where the model is data, not code — one definition drives both a browser studio and a Python engine that must agree cell-for-cell, against a normative spec written first. | `Python` `TypeScript` |
| **[opencode-dotfiles](https://github.com/FlintsXzzz/opencode-dotfiles)** | Portable OpenCode setup: one-command installer, autonomous orchestrator, subagents, skills, MCP servers. Fully templated so secrets never land in the repo. | `JavaScript` |

## Also public

- **Learning projects:** [inventory-tracker](https://github.com/FlintsXzzz/inventory-tracker) (Streamlit data-editor demo over SQLite) · [skills-copilot-codespaces-vscode](https://github.com/FlintsXzzz/skills-copilot-codespaces-vscode) and [copilot-codespaces-vscode](https://github.com/FlintsXzzz/copilot-codespaces-vscode) (GitHub Skills and course exercises)
- **Forks I build on:** [AGORA-updt](https://github.com/FlintsXzzz/AGORA-updt) (upstream: [LDNBillioner/AGORA](https://github.com/LDNBillioner/AGORA), where AGORA started) · [OpenAgentsControl](https://github.com/FlintsXzzz/OpenAgentsControl) (plan-first agent framework)
- **Not my code:** [Mark-LV-main](https://github.com/FlintsXzzz/Mark-LV-main) is a copy of [FatihMakes' Mark LV](https://github.com/FatihMakes) that I run and study.

## Getting help

Open an issue or a discussion on any repo above — that's the fastest way to reach me. I'm open to collaborating on firmware, sensor pipelines, and small-business automation.
