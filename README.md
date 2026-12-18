<p align="center">
  <img src="./banner.svg" alt="Profesor • LeleXyz" width="100%">
</p>

<h1 align="center">Halo, gue Profesor 👋</h1>

<p align="center">
  Builder dari Indonesia yang suka ngulik <b>ESP32 / embedded</b>, <b>eksperimen AI</b>,
  <b>bot WhatsApp</b>, dan <b>automation</b>. Kebanyakan proyek di sini lahir dari rasa
  penasaran: <i>“ini bisa dibikin lebih gampang nggak, sih?”</i> — lalu di-build beneran.
</p>

<p align="center">
  <img alt="ESP32" src="https://img.shields.io/badge/ESP32-embedded-22c55e?style=flat-square&logo=espressif&logoColor=white">
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-Arduino-14532d?style=flat-square&logo=cplusplus&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-Node.js-166534?style=flat-square&logo=nodedotjs&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-automation-15803d?style=flat-square&logo=python&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-052e16?style=flat-square&logo=githubactions&logoColor=white">
</p>

---

## 🚀 Featured projects

### 📡 [Marauder Web Control — LeleXyz Edition](https://github.com/lmob3381-tech/marauder)

ESP32 Marauder yang biasanya dikontrol lewat serial USB, gue bikin bisa dikontrol
penuh dari **Web UI** — tanpa kabel nempel terus.

- Satu ESP32 DevKit V1: idle jadi AP kontrol `ajaib` di `192.168.4.1`, tool radio
  jalan pakai timer detik, AP mati selama tool kerja lalu hidup lagi otomatis.
- UI putih-hijau mobile-first: scan AP, tap-to-select, generate SSID dari nama
  manual, beacon spam SSID terpilih.
- Varian **OLED SSD1306 + joystick** buat kontrol lokal tanpa HP.
- Firmware merged siap flash di offset `0x0`, rilis publik siap pakai.

### ⚙️ [Ilmiscrape](https://github.com/lmob3381-tech/Ilmiscrape)

Playground automation + **heavy-run di GitHub Actions**: proyek berat
(render / build / compile) dibungkus ZIP dengan satu entrypoint `.sh`, dijalankan
di Actions, hasilnya diambil sebagai artifact. Di dalamnya juga ada base bot
WhatsApp sederhana berbasis Baileys (`.ping`, `.menu`, `.echo`).

### 🎬 Juga lagi dibangun

- **[lelexyz](https://github.com/lmob3381-tech/lelexyz)** — editor motion graphics
  & video Android ringan (Kotlin), import XML, preset 5MB, export MP4.
- **[OpenCut-Android](https://github.com/lmob3381-tech/OpenCut-Android)** — video
  editor Android native (Jetpack Compose & Kotlin) buat perangkat 32-bit & 64-bit.

---

## 🧰 Yang lagi gue ulik

- **Embedded** — ESP32, Wi-Fi/BLE tooling, OLED + joystick UI, firmware yang enak dipakai.
- **AI experiments** — nyoba model & workflow AI buat bantu build proyek nyata.
- **Bots & automation** — WhatsApp bot, GitHub Actions, script kecil yang ngirit waktu.
- **Video & media** — Remotion dan render otomatis.

## 📌 Prinsip build

> Satu run yang disiapkan teliti lebih baik daripada sepuluh run trial-and-error.

- Hasil harus siap dites, bukan cuma “compile sukses”.
- Dokumentasi jujur: yang belum dites di hardware, ditulis belum.
- Otomatisasi yang nggak buang-buang resource orang lain.

---

<p align="center">
  <sub>Profesor • LeleXyz — build it, flash it, ship it.</sub>
</p>
