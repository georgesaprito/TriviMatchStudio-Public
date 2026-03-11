# TriviMatchStudio 🎙️

### **The Professional Command Center for the Modern Trivia Host.**

[![Platform: macOS](https://img.shields.io/badge/Platform-macOS-black.svg?style=flat&logo=apple)](https://developer.apple.com/macos/)
[![Language: Swift 6.0](https://img.shields.io/badge/Language-Swift%206.0-orange.svg?style=flat&logo=swift)](https://swift.org)
[![Framework: SwiftUI](https://img.shields.io/badge/Framework-SwiftUI-blue.svg?style=flat&logo=swift)](https://developer.apple.com/xcode/swiftui/)

**TriviMatchStudio** is a high-fidelity macOS production suite designed for the "Pub Quiz" purist. Built to replace clunky slideshows and manual spreadsheets, it provides an all-in-one interface for the live-event environment. From precision audio clipping to a logic-gated digital scorecard, it is a reliable toolkit for professional hosts, fundraisers, and elite game-night creators.

---

## 🚀 Key Features

* **The Match Creator:** A unified workspace to develop text, image, and audio-based rounds from start to finish, optimized for a rapid build workflow.
* **Precision Audio Trimming:** A custom interface leveraging **AVFoundation** that allows hosts to define "Hint" and "Reveal" segments from local audio files using draggable range handles.
* **Automated Audio Logic:** Built-in support for automated looping (up to 3x) and configurable delays (up to 10s) between hint playbacks, with manual host override available at any time.
* **Dual-Window Presentation:** Utilizing **AppKit** multi-display windowing, the host manages the "Control Center" on their Mac while the audience sees a dedicated, full-screen **Audience View** via HDMI or AirPlay.
* **Tag-Based Digital Scorecard:** Ditch the scratchpad. Grade answers using "All-or-Nothing" or "Per-Tag" logic. Toggling answer tags (Gray to Green) calculates scores instantly and updates the audience-facing leaderboard.
* **Strategic "Gold Star" Tracking:** Built-in logic for the classic "Double Score" sticker. The app tracks which teams have played their multiplier and prevents accidental double-usage across rounds.
* **Local-First Reliability:** Zero internet dependency. All media, matches, and records are stored locally via **SwiftData**, ensuring the show goes on even if the venue’s Wi-Fi fails.

---

## 🛠 Tech Stack

* **UI Framework:** 100% SwiftUI for a modern, responsive host interface.
* **Persistence:** **SwiftData** for managing relational scoring records and match metadata.
* **Media Engine:** **AVFoundation** for precision audio clipping, playback, and timing logic.
* **Architecture:** A hybrid **SwiftUI + AppKit** approach to handle advanced multi-window management and external display placement (`AudienceWindowController`).

---

## 🎭 The Workflow

1.  **Build:** Create media-rich rounds. Use draggable handles to clip your audio hints and reveals.
2.  **Present:** Launch the Audience View on the big screen while keeping the Control Center on your Mac.
3.  **Collect & Score:** As teams hand in paper slips, enter their names and toggle the "Answer Tags" they got right. 
4.  **Strategize:** Apply the "Gold Star" double-score multiplier to a team's chosen round.
5.  **Reveal:** Walk the audience through the answers on-screen; the leaderboard updates automatically.
6.  **Celebrate:** Crown the winner with a dedicated results screen and automated confetti.

---

## 🏗 Roadmap
- [ ] **Asset Optimization:** Transitioning from binary blob storage to a dedicated file-system-based asset library.
- [ ] **Clip Baking:** Implementation of a "Baking" engine to export only selected audio segments to minimize disk footprint.
- [ ] **Visual Waveforms:** Future integration of waveform visualization within the audio trimming interface.

---

## 👨‍💻 Author
**George Saprito** *Developing tools for the people who make game nights happen.*
