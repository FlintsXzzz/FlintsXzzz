# Faiz Satya

**Sistem tertanam & AI terapan** — firmware yang tahan terhadap sensor sungguhan, dan alat yang tetap berguna bagi penggunanya.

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

## Tentang

Saya mengerjakan kedua ujungnya: ESP32 yang membaca sensor berisik dan tetap boot di ruang kelas, serta lapisan Python atau TypeScript yang membuat datanya berguna setelahnya. Pekerjaan dimulai dari batasan fisik — lampu yang tidak boleh membuang daya, struk yang harus menjadi baris database — dan berakhir dengan diagram wiring, model casing, dan alasan sebuah ambang ditetapkan pada nilai itu, tersimpan di sebelah kodenya.

**Tanya saya soal:** firmware ESP32, kalibrasi sensor, pipeline OCR, desain yang dimulai dari spesifikasi.

## Karya pilihan

| Repository | Isinya | Stack |
| --- | --- | --- |
| **[smartlux](https://github.com/FlintsXzzz/smartlux)** | Lampu otomatis hemat energi untuk praktikum fisika. Pemicu LDR + PIR, konsumsi dayanya sendiri diukur lewat INA219, status di OLED, dashboard web lokal lewat WiFi — dirilis bersama casing OpenSCAD parametris dan harness evaluasi tampilan. | `C++` `ESP32` |
| **[floodalert](https://github.com/FlintsXzzz/floodalert)** | Alat peraga peringatan ketinggian air berbasis sensor konduktivitas dan LCD 20×4. Satu ambang dengan histeresis, plus mode eskalasi empat level opsional di balik compile flag — trade-off antara "demo sederhana" dan "alarm yang berguna" dicatat sebagai ADR, bukan dibiarkan implisit. | `C++` `ESP32` |
| **[AGORA](https://github.com/FlintsXzzz/AGORA)** | Sistem operasional untuk UMKM: WhatsApp masuk, OCR struk, data transaksi dan inventaris terstruktur keluar. Dibangun sebagai MVP untuk menguji apakah otomatisasi struk sepadan dengan biaya integrasinya. | `Python` |
| **[eduvibe-hub](https://github.com/FlintsXzzz/eduvibe-hub)** | Aplikasi sekolah untuk siswa, bisa dipasang sebagai PWA: ekonomi koin dengan kantin dan marketplace antar-siswa, mood check-in dan progres level, smart gradebook, portofolio digital, booking fasilitas, absensi biometrik. | `React` `Supabase` |
| **[universal-cellular-automata](https://github.com/FlintsXzzz/universal-cellular-automata)** | Cellular automata di mana model adalah data, bukan kode — satu definisi menjalankan studio browser dan engine Python sekaligus, dan keduanya harus sepakat sel per sel terhadap spesifikasi normatif yang ditulis lebih dulu. | `Python` `TypeScript` |
| **[opencode-dotfiles](https://github.com/FlintsXzzz/opencode-dotfiles)** | Setup OpenCode portabel: installer satu perintah, orkestrator otonom, subagent, skill, MCP server. Sepenuhnya templated sehingga rahasia tidak pernah masuk repo. | `JavaScript` |

## Juga publik

- **Proyek belajar:** [inventory-tracker](https://github.com/FlintsXzzz/inventory-tracker) (demo `st.data_editor` Streamlit di atas SQLite) · [skills-copilot-codespaces-vscode](https://github.com/FlintsXzzz/skills-copilot-codespaces-vscode) dan [copilot-codespaces-vscode](https://github.com/FlintsXzzz/copilot-codespaces-vscode) (latihan GitHub Skills dan kursus)
- **Fork yang saya kembangkan:** [AGORA-updt](https://github.com/FlintsXzzz/AGORA-updt) (upstream: [LDNBillioner/AGORA](https://github.com/LDNBillioner/AGORA), titik awal AGORA) · [OpenAgentsControl](https://github.com/FlintsXzzz/OpenAgentsControl) (framework agent plan-first)
- **Bukan kode saya:** [Mark-LV-main](https://github.com/FlintsXzzz/Mark-LV-main) adalah salinan proyek [Mark LV milik FatihMakes](https://github.com/FatihMakes) yang saya jalankan dan pelajari.

## Menghubungi

Buka issue atau discussion di repo mana pun di atas — itu cara tercepat menghubungi saya. Saya terbuka untuk kolaborasi pada firmware, pipeline sensor, dan otomasi usaha kecil.
