# The Morning Call

A self-contained, completely offline web application designed to anchor a daily Heathen practice at the threshold of the day. Styled in a minimalist Nordic palette of dark slate, silver, and deep forest green, **The Morning Call** brings together Elder Futhark rune divination, the complete *Hávamál*, reflective journaling, and Viking Age historical lore in a single HTML file.

---

## Features

- **24 Elder Futhark Runes:** Draw a daily stave (upright or *merkstave*), or manually select the rune pulled from your physical bag. Includes a searchable **Elder Futhark** reference archive.
- **Complete *Hávamál* (164 Stanzas):** Read every stanza in both Old Norse and English side-by-side, with Previous/Next controls, direct stanza jump, and keyword search.
- **1,000 Viking Age Spiritual Facts:** Explore a no-repeat deck of historically grounded facts spanning ten categories:
  - Deities & Myth
  - Archaeology
  - Runes & Magic
  - Death & Afterlife
  - Ritual & Blóts
  - Household & Spirits
  - Eddas & Sagas
  - Cosmology & Fate
  - Sacred Law & Society
  - Nature, Animals & Lore
- **Integrated Reflection & Chronicle:** Record daily reflections connecting your rune pull and stanza. All entries are saved locally in the **Chronicle** tab with search, JSON export, and JSON import for backups.
- **Evening Vigil Companion:** Track a weekly study rotation to balance morning consultation with evening study.
- **Personalized Setup:** Prompts for your name on first launch and saves it locally in the header (editable anytime via **Change Name**).
- **One-Click Copy:** Copy your daily call cleanly to the clipboard for personal notes or sharing.

---

## Getting Started

Because **The Morning Call** has zero external dependencies, there is nothing to install, compile, or configure.

1. Download or clone this repository.
2. Open `morning_call.html` in any modern desktop or mobile web browser (Chrome, Firefox, Edge, Safari).
3. Enter your name when prompted on first launch.
4. Click **Draw Today's Call** to begin your ritual.

> **Tip:** Bookmark the local file in your browser or save it to your home screen for quick daily access—no internet connection is ever required.

---

## Privacy & Offline Storage

- **100% Offline:** All scripts, styles, icons, data, and imagery are embedded directly inside `morning_call.html`. No CDNs, external fonts, API calls, or analytics are used.
- **Local Data Only:** Your name, seen fact history, and Chronicle entries are stored solely in your browser's `localStorage`. Nothing leaves your device.
- **Backups:** Use the **Export** and **Import** buttons in the **Chronicle** tab to back up or transfer your journal entries as a JSON file.

---

## File Structure

```text
.
├── morning_call.html   # Complete self-contained application
└── README.md           # Project documentation

Copyright
All Rights Reserved Gothi Hjortarvé Eikvarðr 2026

