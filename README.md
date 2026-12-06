# Software Portfolio — Moustafa Askar

**Full-Stack · Mobile · Automatisierung**

Ich entwickle plattformübergreifende Anwendungen – von der Web-Plattform über die Desktop-App bis zur mobilen App. Mein Fokus liegt auf nachvollziehbaren Datenmodellen, sauberer Struktur und Produkten, die im Alltag funktionieren.

Aktuell suche ich eine **Ausbildung als Fachinformatiker für Anwendungsentwicklung (m/w/d)** zum **01.08.2027** (früher möglich). Ich bin umzugsbereit nach Deutschland (Ausbildungsvisum erforderlich); die telc B2-Prüfung habe ich abgelegt und warte auf das Ergebnis.

## Arbeitsweise

Ich entwickle meine Projekte eigenständig und nutze moderne KI-Werkzeuge als
Unterstützung für Recherche, Boilerplate und schnelleres Iterieren. Anforderungen,
Architektur, Datenmodelle und die Integration der Komponenten verantworte ich
selbst und kann die zentralen Entscheidungen im Code erklären.

---

## Ausgewählte Projekte

### Coursesify — Geschützte E-Learning-Plattform
[![Coursesify Website](assets/coursesify-home.png)](https://coursesify.vercel.app/en)

Drei miteinander verbundene Teile: eine Next.js-Website mit API, eine Flutter-Lern-App für fünf Plattformen und ein internes Electron-Admin-Tool mit FFmpeg/AES-128-HLS-Pipeline. Die Website dient heute als Marketing-, Legal-, Kontakt- und Download-Seite; die Wiedergabe läuft ausschließlich in der App.

`Next.js` · `Flutter` · `PostgreSQL/Supabase` · `Electron` · `Backblaze B2`

**[Live ansehen](https://coursesify.vercel.app/en)** · **[Case Study](projects/coursesify.md)**

---

### Achtung — Offline-First Sprachlern-App
<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.musno.achtung">
    <img src="assets/achtung-store.png" alt="Achtung im Google Play Store" width="720">
  </a>
</p>

Mobile Lern-App für Deutsch (A1–B2) mit Offline-Übersetzung, OCR-Scanner, Aussprachetraining und Vokabeljournal. Veröffentlicht im Google Play Store.

`Flutter` · `Dart` · `SQLite/Drift` · `Google ML Kit` · `TTS/STT` · `OCR`

**[Google Play](https://play.google.com/store/apps/details?id=com.musno.achtung)** · **[Case Study](projects/achtung.md)**

---

### Bewerbungshelfer — Anschreiben-Generator & PDF-Bewerbungsmappe
<p align="center">
  <a href="https://bewerbungshelfer-six.vercel.app/">
    <img src="assets/bewerbungshelfer-preview.png" alt="Bewerbungshelfer – bearbeitbare Firmenkarten nach der KI-Recherche" width="720">
  </a>
</p>

Kostenlose, datenschutzfreundliche Web-App für Ausbildungsbewerbungen in Deutschland: erstellt pro Firma ein DIN-5008-orientiertes Anschreiben mithilfe eines beliebigen KI-Chatbots per Copy-Paste-Prompt und führt Anschreiben, Lebenslauf und Zeugnisse zu einer komprimierten PDF zusammen. Läuft vollständig im Browser ohne Uploads, mit mehrsprachiger Oberfläche (DE/EN/AR), Bewerbungsliste und Batch-Export. Wird bereits von echten Nutzern für Ausbildungsbewerbungen verwendet.

`React` · `TypeScript` · `Vite` · `Tailwind` · `pdf-lib` · `pdf.js` · `Vercel`

**[Live ansehen](https://bewerbungshelfer-six.vercel.app/)** · **[Repository](https://github.com/Musn0o/Bewerbungshelfer)** · **[Video](https://youtu.be/iYjAwfZAKuY)**

---

### Denk Fix Online — Echtzeit-Multiplayer-Lernspiel
<p align="center">
  <img src="assets/denkfix-logo.png" alt="Denk Fix Logo" width="160">
</p>

Browserbasiertes Mehrspieler-Spiel zum deutschen Wortschatzaufbau mit Raum-Codes, Live-Ranking, serverautoritativer Zeitsteuerung und PWA-Unterstützung.

`React` · `Node.js` · `Socket.IO` · `PWA`

**[Repository](https://github.com/Musn0o/Denk-Fix-Online)**

---

### Mayo — Digitale Befunderfassung
<p align="center">
  <img src="assets/mayo-sample.jpg" alt="Mayo Beispieldaten" width="640">
</p>

Mobile und Desktop-Anwendung zur Digitalisierung von Befunden im schulzahnmedizinischen Bereich: Offline-Datenhaltung, Speech-to-Text, CSV-Import/Export und PDF-Berichte. Wird täglich von einer zahnmedizinischen Fachkraft und weiteren Anwendern genutzt.

`Kotlin/Android` · `Room` · `Python/PySide6` · `Speech-to-Text` · `PDF`

**[Repository](https://github.com/Musn0o/Mayo)** · **[Case Study](projects/mayo.md)**

---

### Undertow — Browser-Arcade-Spiel
<p align="center">
  <a href="https://musn0o.github.io/undertow/">
    <img src="assets/undertow.png" alt="Undertow Gameplay" width="720">
  </a>
</p>

Endless-Unterwasser-Arcade-Spiel für YouTube Playables mit Cloud-Saves, Rewarded Ads, Daily Missions und vollständig zur Laufzeit generierten Assets.

`TypeScript` · `Phaser 3` · `Vite`

**[Live spielen](https://musn0o.github.io/undertow/)** · **[Repository](https://github.com/Musn0o/undertow)**

---

### Weitere Projekte

| Projekt | Beschreibung | Stack | Link |
| --- | --- | --- | --- |
| **ClipStitch** | Lokale KI-gestützte Videoproduktion: Szenenplanung, Voiceover, FFmpeg-Assembly | Python, Gradio, FFmpeg, TTS, LLM-APIs | [Repository](https://github.com/Musn0o/clipstitch) |
| **Depth-Mesh** | Blender-Add-on: Bild → Tiefenkarte → 3D-Mesh mittels ONNX | Python, Blender, ONNX | [Repository](https://github.com/Musn0o/Depth-Mesh) |
| **Gemma-3-270M LoRA** | Fine-Tuning eines Sprachmodells für Deutsch↔Englisch-Übersetzung | Python, PEFT/LoRA, Hugging Face | [Repository](https://github.com/Musn0o/G3_270M_GE_translate) |
| **LebenslaufPro** | Streamlit-App zur Erstellung deutscher Bewerbungsmappen mit Typst | Python, Streamlit, Typst | [Repository](https://github.com/Musn0o/LebenslaufPro) |

---

## Technischer Überblick

- **Sprachen:** TypeScript, JavaScript, Python, Dart, Kotlin, SQL, HTML/CSS
- **Frontend:** React, Next.js, Vite, Tailwind, Flutter, Phaser, PySide6
- **PDF & Dokumente:** pdf-lib, pdf.js, Typst
- **Backend:** Node.js, Express, Socket.IO, REST-APIs
- **Datenbanken:** PostgreSQL, SQLite, Supabase, Room, Drift
- **Tools:** Git/GitHub, GitHub Actions, Linux, VS Code, Android Studio, Electron, Vercel, Netlify
- **KI & Medien:** Google ML Kit, ONNX, LoRA/PEFT, LLM-APIs, FFmpeg, TTS/STT, OCR

---

## Kontakt

**Moustafa Askar**  
Alexandria, Ägypten · umzugsbereit nach Deutschland  
E-Mail: [askarmoustafa@yahoo.com](mailto:askarmoustafa@yahoo.com)  
GitHub: [github.com/Musn0o](https://github.com/Musn0o)
