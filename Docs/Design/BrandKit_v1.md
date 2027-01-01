# Brand Kit (v1) — Classic Tabletop Catan Palette

Designed to give players the **immediate, physical Catan board feel** without over-designing. All tokens are ready to drop into Penpot color styles and CSS variables.

---

## 1. Tabletop & Board Frame

| Token | Hex | Usage |
| :--- | :--- | :--- |
| `surface-table` | `#F4EFE6` | Warm parchment/linen table background |
| `surface-panel` | `#FFFFFF` | HUD cards, modals, action tray |
| `surface-panel-alt` | `#EAE2D3` | Secondary trays, disabled/muted surfaces |
| `sea-water` | `#2B7BBB` | Ocean border surrounding the 19-hex island |
| `port-wood` | `#8D5B34` | Harbor piers & border accents |
| `ink-primary` | `#1F1A17` | Primary text, borders, outlines |
| `ink-secondary` | `#5C534A` | Labels, counts, secondary info |
| `border-subtle` | `#D6CBB8` | Card dividers & tray borders |

---

## 2. Terrain Hexes & Resource Colors

Each resource card uses the same color family as its terrain hex for instant recognition.

| Terrain (Resource) | Hex Fill | Card / Badge Accent | Feel |
| :--- | :--- | :--- | :--- |
| **Forest** (Lumber) | `#2E6B3E` | `#235430` | Deep pine green |
| **Hills** (Brick) | `#B84A32` | `#963824` | Terracotta clay |
| **Pasture** (Wool) | `#84B84A` | `#669434` | Bright meadow green |
| **Fields** (Grain) | `#E5B53B` | `#C7961F` | Golden wheat |
| **Mountains** (Ore) | `#6E747A` | `#52575C` | Slate stone gray |
| **Desert** (None) | `#DFC79A` | — | Warm sand |

### Board Tokens
- **Number Discs:** `#FAF5E8` fill with `#1F1A17` border; numbers `2–5, 9–12` in `#1F1A17`, high-probability **`6` and `8` in `#C62828`** (classic Catan red).
- **Robber:** `#262322` (charcoal token with `#FAF5E8` outline so it stands out on any hex).
- **Development Cards:** `#3D3466` (deep indigo/royal card back & badge).

---

## 3. Player Piece Colors (4-Player Max)

Classic physical Catan piece colors, tuned for crisp contrast on both the board and HUD:

| Player Color | Fill | Border / Contrast |
| :--- | :--- | :--- |
| **Red** | `#D32F2F` | `#7F1D1D` |
| **Blue** | `#1976D2` | `#0D3C6E` |
| **Orange** | `#F57C00` | `#8C4400` |
| **White** | `#F8F9FA` | `#3A3530` *(dark outline essential on light hexes/cards)* |

---

## 4. UI Semantic & Audio States

| Token | Hex | Usage |
| :--- | :--- | :--- |
| `status-success` | `#2E7D32` | Trade Accepted, Ready, Audio Mic Live |
| `status-error` | `#C62828` | Illegal-spot toast, House Full, Kick/Stop |
| `status-warning` | `#ED6C02` | Disconnected player, 30s Admin handover timer |
| `status-frozen` | `#78716C` | Frozen seat (`4 → 3` dropped/kicked player) |

---

## 5. Typography (Simple & Readable)

- **Primary UI Font:** `Inter` (or system sans-serif fallback) — clean, high legibility on desktop and mobile.
- **Numbers / VPs / Card Counts / Dice:** `tabular-nums` enabled so counters never jitter when updating live.
- **Scale:**
  - Screen / Modal Title: `20px` Bold
  - Section / Player Name: `14px–16px` SemiBold
  - Body / Action Button: `14px` Medium
  - Compact Mobile HUD / Badges: `12px` SemiBold

---

## 6. How We Use This in Penpot

We will build the **low-fi wireframes** using these exact **Brand Kit colors** for the **board, terrain hexes, player pieces, and status badges** (keeping UI chrome clean and minimal) so you immediately feel the real tabletop vibe without spending time on decorative polish.
