# Faiz Satya

**Embedded systems & applied AI** — firmware that survives real sensors, tools that survive real users.

<p align="left">
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white">
  <img alt="ESP32" src="https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white">
  <img alt="PlatformIO" src="https://img.shields.io/badge/PlatformIO-F5822A?logo=platformio&logoColor=white">
  <img alt="Arduino" src="https://img.shields.io/badge/Arduino-00979D?logo=arduino&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black">
  <img alt="React" src="https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white">
  <img alt="OpenSCAD" src="https://img.shields.io/badge/OpenSCAD-F9D72C?logo=openscad&logoColor=black">
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white">
</p>

📍 Indonesia &nbsp;·&nbsp; **[English](#english)** &nbsp;·&nbsp; **[Bahasa Indonesia](#bahasa-indonesia)**

---

## English

### What I'm working on

**[SMARTLUX](https://github.com/FlintsXzzz/smartlux)** · `C++ / ESP32`
Automatic energy-saving lamp for a physics practicum. Reads an LDR and PIR, measures its own consumption over INA219, drives an OLED, and serves a local web dashboard over WiFi. Shipped with the firmware, a parametric OpenSCAD enclosure, and an evaluation harness for the dashboard UI.

**[FLOODALERT](https://github.com/FlintsXzzz/floodalert)** · `C++ / ESP32`
Water-level warning device built on a conductivity sensor and a 20×4 LCD. Single-threshold mode with hysteresis, plus an optional four-level escalation mode behind a compile flag — the trade-off between "simple demo" and "useful alarm" written down as an ADR rather than left implicit.

**[AGORA](https://github.com/FlintsXzzz/AGORA)** · `Python`
Operations system for small businesses (UMKM): WhatsApp in, OCR on receipts, structured transaction and inventory data out. Built as an MVP to test whether receipt automation is actually worth the integration cost.

**[eduvibe-hub](https://github.com/FlintsXzzz/eduvibe-hub)** · `TypeScript / React`
Student-facing school app, installable as a PWA. An in-app coin economy with a cafeteria and peer marketplace, mood check-ins and level progress, a smart gradebook, digital portfolio, facility booking, and biometric attendance — React + TypeScript on Supabase, with an admin view over the economy, inventory, and wellness.

**[Universal Cellular Automata](https://github.com/FlintsXzzz/universal-cellular-automata)** · `Python / TypeScript`
A cellular-automata platform where the model is data, not code. One model definition drives both a browser studio and a Python scientific engine, with a normative `SEMANTICS.md` written first so the two implementations agree cell-for-cell. Not just Conway's Life — 1D/2D/3D grids, arbitrary neighbourhoods, four boundary conditions, discrete or continuous cell values.

**[opencode-dotfiles](https://github.com/FlintsXzzz/opencode-dotfiles)** · `JavaScript`
Portable OpenCode setup: one-command installer, autonomous orchestrator, subagents, skills, and MCP servers. Fully templated with env-based install so secrets never land in the repo.

### Everything else

The rest of my repositories, including the ones I learned from and the ones I forked — labelled as what they are.

| Repository | What it is |
| --- | --- |
| [inventory-tracker](https://github.com/FlintsXzzz/inventory-tracker) · `Python` | A Streamlit `st.data_editor` demo over SQLite. Where I learned editable tables, kept because it still works. |
| [Mark-LV-main](https://github.com/FlintsXzzz/Mark-LV-main) · `Python` | A local copy of [FatihMakes' Mark LV](https://github.com/FatihMakes) — a real-time voice assistant on the Gemini Live API with a nine-model fallback ladder. Run and studied, not written by me. |
| [skills-copilot-codespaces-vscode](https://github.com/FlintsXzzz/skills-copilot-codespaces-vscode) | GitHub Skills exercise: Copilot in Codespaces. |
| [AGORA-updt](https://github.com/FlintsXzzz/AGORA-updt) · `Python` | Fork of [LDNBillioner/AGORA](https://github.com/LDNBillioner/AGORA) — where AGORA started, before I rebuilt it. |
| [OpenAgentsControl](https://github.com/FlintsXzzz/OpenAgentsControl) | Fork of OpenAgentsControl — a plan-first agent framework with approval-gated execution across TypeScript, Python, Go and Rust. |
| [copilot-codespaces-vscode](https://github.com/FlintsXzzz/copilot-codespaces-vscode) | Fork of GitHub's Copilot-in-Codespaces course. |

### How I work

I write the spec before the implementation when correctness is hard to eyeball — a normative document, then two engines that have to match it. For hardware, the physical constraint goes in the repo next to the code: wiring diagrams, enclosure models, and the reason a threshold is what it is.

---

## Bahasa Indonesia

### Yang sedang saya kerjakan

**[SMARTLUX](https://github.com/FlintsXzzz/smartlux)** · `C++ / ESP32`
Lampu otomatis hemat energi untuk praktikum fisika. Membaca LDR dan PIR, mengukur konsumsi dayanya sendiri lewat INA219, menampilkan status di OLED, dan menyajikan dashboard web lokal lewat WiFi. Dirilis bersama firmware, casing OpenSCAD parametris, dan harness evaluasi tampilan dashboard.

**[FLOODALERT](https://github.com/FlintsXzzz/floodalert)** · `C++ / ESP32`
Alat peraga peringatan ketinggian air berbasis sensor konduktivitas dan LCD 20×4. Mode satu ambang dengan histeresis, plus mode eskalasi empat level opsional di balik compile flag — trade-off antara "demo sederhana" dan "alarm yang benar-benar berguna" ditulis sebagai ADR, bukan dibiarkan implisit.

**[AGORA](https://github.com/FlintsXzzz/AGORA)** · `Python`
Sistem operasional untuk UMKM: WhatsApp masuk, OCR struk, data transaksi dan inventaris terstruktur keluar. Dibangun sebagai MVP untuk menguji apakah otomatisasi struk sepadan dengan biaya integrasinya.

**[eduvibe-hub](https://github.com/FlintsXzzz/eduvibe-hub)** · `TypeScript / React`
Aplikasi sekolah untuk siswa, bisa dipasang sebagai PWA. Ekonomi koin internal dengan kantin dan marketplace antar-siswa, mood check-in dan progres level, smart gradebook, portofolio digital, booking fasilitas, serta absensi biometrik — React + TypeScript di atas Supabase, dengan tampilan admin untuk ekonomi, inventaris, dan wellness.

**[Universal Cellular Automata](https://github.com/FlintsXzzz/universal-cellular-automata)** · `Python / TypeScript`
Platform cellular automata di mana model adalah data, bukan kode. Satu definisi model menjalankan studio browser dan engine ilmiah Python sekaligus, dengan `SEMANTICS.md` normatif yang ditulis lebih dulu agar kedua implementasi sepakat sel per sel. Bukan hanya Conway's Life — grid 1D/2D/3D, neighbourhood bebas, empat kondisi batas, nilai sel diskret atau kontinu.

**[opencode-dotfiles](https://github.com/FlintsXzzz/opencode-dotfiles)** · `JavaScript`
Setup OpenCode portabel: installer satu perintah, orkestrator otonom, subagent, skill, dan MCP server. Sepenuhnya templated dengan instalasi berbasis env sehingga rahasia tidak pernah masuk ke repo.

### Sisanya

Repo lainnya, termasuk yang saya pakai untuk belajar dan yang saya fork — disebut apa adanya.

| Repository | Isinya |
| --- | --- |
| [inventory-tracker](https://github.com/FlintsXzzz/inventory-tracker) · `Python` | Demo `st.data_editor` Streamlit di atas SQLite. Tempat saya belajar tabel yang bisa diedit, disimpan karena masih jalan. |
| [Mark-LV-main](https://github.com/FlintsXzzz/Mark-LV-main) · `Python` | Salinan lokal proyek [Mark LV milik FatihMakes](https://github.com/FatihMakes) — asisten suara real-time di Gemini Live API dengan fallback sembilan model. Saya jalankan dan pelajari, bukan saya tulis. |
| [skills-copilot-codespaces-vscode](https://github.com/FlintsXzzz/skills-copilot-codespaces-vscode) | Latihan GitHub Skills: Copilot di Codespaces. |
| [AGORA-updt](https://github.com/FlintsXzzz/AGORA-updt) · `Python` | Fork [LDNBillioner/AGORA](https://github.com/LDNBillioner/AGORA) — titik awal AGORA, sebelum saya bangun ulang. |
| [OpenAgentsControl](https://github.com/FlintsXzzz/OpenAgentsControl) | Fork OpenAgentsControl — framework agent plan-first dengan eksekusi berbasis persetujuan untuk TypeScript, Python, Go, dan Rust. |
| [copilot-codespaces-vscode](https://github.com/FlintsXzzz/copilot-codespaces-vscode) | Fork kursus Copilot di Codespaces milik GitHub. |

### Cara saya bekerja

Saya menulis spesifikasi sebelum implementasi ketika kebenarannya sulit dinilai dengan mata — dokumen normatif dulu, lalu dua engine yang harus memenuhinya. Untuk hardware, batasan fisiknya masuk ke repo bersama kodenya: diagram wiring, model casing, dan alasan sebuah ambang ditetapkan pada nilai tertentu.

---

<sub>Open to collaborating on firmware, sensor pipelines, and small-business automation. The best way to reach me is an issue or discussion on any of the repos above.<br>
Terbuka untuk kolaborasi pada firmware, pipeline sensor, dan otomasi usaha kecil. Cara tercepat menghubungi saya adalah lewat issue atau discussion di repo di atas.</sub>
