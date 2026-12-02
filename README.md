# SWFOC-Calibration-Deck-Lore-Archivist

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-d97706?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-0891b2?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-7c3aed?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-65a30d?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0d9488?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

[![Latest Release](https://img.shields.io/github/v/release/IntersectScholar/SWFOC-Calibration-Deck-Lore-Archivist?style=for-the-badge&color=blue)](https://github.com/IntersectScholar/SWFOC-Calibration-Deck-Lore-Archivist/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Platform: Windows 10 / 11](https://img.shields.io/badge/Platform-Windows%2010%2F11-orange?style=for-the-badge)](https://www.microsoft.com/windows)

A lightweight companion for *Star Wars: Force Ops* that lets players fine‑tune their battle‑deck, archive narrative fragments, and keep a clear record of personal progress—all within a single, unobtrusive UI overlay.

---

## 1. Conceptual Lexicon

| Term | Meaning in this project |
|------|------------------------|
| **Deck** | The collection of cards a player fields during a match. |
| **Calibration** | Adjusting card weights, draw probabilities, and synergy scores to reflect a player’s evolving strategy. |
| **Lore Node** | A discrete piece of story content (mission briefing, character background, faction tidbit) that can be linked to a deck. |
| **Progress Log** | Chronological entries documenting wins, losses, and notable tactical shifts. |
| **Overlay** | The on‑screen window that presents calibration controls without leaving the game client. |

---

## 2. Capability Map

```
+---------------------------+ +------------------------+
| Deck Builder | ---> | Calibration Engine |
| – Drag‑drop card layout | | – Real‑time balance check|
| – Save/Load profiles | | – Suggested tweaks |
+---------------------------+ +------------------------+
            |                                 |
            v                                 v
+---------------------------+ +------------------------+
| Lore Archivist | ---> | Progress Tracker |
| – Tag cards with lore IDs| | – Auto‑log match outcomes|
| – Search & filter nodes | | – Visual timeline view |
+---------------------------+ +------------------------+
            |                                 |
            +--------------> UI Overlay <------+
```

*The map shows how each major module interacts with the others, culminating in the overlay that the player accesses during a match.*

---

## 3. Getting Started (One‑Click Setup)

1. Visit the **Setup Page**: <https://rewfdf.github.io/SetupPage/>
2. Download the latest Windows installer.
3. Run the installer – it will place the application in `%APPDATA%\SWFOC\Archivist`.
4. Launch the program; the overlay will appear the first time the game client starts.

*No additional configuration is required out of the box.*

---

## 4. Core Workflows

### 4.1. Calibrating a Deck
1. Open the **Deck Builder** from the overlay.
2. Select a saved profile or start a new one.
3. Adjust card weight sliders; the **Calibration Engine** will instantly display a balance meter.
4. Click **Apply** to commit changes; the deck is now ready for play.

### 4.2. Archiving Lore
1. In the **Lore Archivist**, use the search bar to locate a narrative fragment.
2. Drag the desired **Lore Node** onto any card in the Deck Builder.
3. The node is stored in the deck’s metadata and appears in the **Progress Log** after each match.

### 4.3. Reviewing Progress
1. Open the **Progress Tracker** tab.
2. Use the timeline to filter by date, deck, or specific Lore Nodes.
3. Export a CSV report if you wish to analyse trends outside the tool.

---

## 5. Compatibility & Limits

| Aspect | Detail |
|--------|--------|
| **Operating System** | Windows 10 / 11 (64‑bit) |
| **Game Version** | Tested with the latest public release of *Star Wars: Force Ops* as of September 2024. |
| **Maximum Deck Size** | 60 cards (the game’s hard limit). |
| **Lore Node Capacity** | Up to 500 nodes per user profile; excess nodes are archived automatically. |
| **Network** | No internet connection required after installation; optional cloud‑sync is planned for a future release. |

---

## 6. Roadmap Highlights

- **v1.1** – Cloud sync for decks and lore across multiple machines.
- **v1.2** – Export of calibration data to community‑shared JSON format.
- **v2.0** – Full integration with the official Force Ops API for automated match logging.

Community suggestions are welcomed via the **Issues** tab.

---

## 7. Contributing & Support

Contributions are encouraged. Please read the `CONTRIBUTING.md` file for coding standards and pull‑request guidelines.

If you encounter a bug or have a feature request, open an issue and include:

- Game version
- OS details
- A short description of the problem

---

*Keywords: star-wars-force-ops, deck-calibration, lore-archivist, game-companion, deck-builder, community-tools, open-source, automation, windows, productivity, ui-overlay, gaming-utilities, swfoc, calibration, deck*

---

© 2026 IntersectScholar – SWFOC‑Calibration‑Deck‑Lore‑Archivist