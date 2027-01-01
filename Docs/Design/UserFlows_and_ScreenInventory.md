# User Flows & Screen Inventory (v1)

Derived directly from [PRD_v1.md](file:///Users/nitish/Documents/Project/catanGame/Docs/Product/PRD_v1.md).  
Purpose: Provide a complete, zero-ambiguity blueprint for low-fi Penpot wireframes and click-through prototyping—without getting stuck in visual polish.

---

## 1. End-to-End User Flows

### Flow 1: Room Creation, Guest Join & Audio Entry

```mermaid
flowchart TD
    A["Landing / Home"] -->|"Create Room"| B["Generate Unguessable Room Link (Creator = Admin)"]
    B --> C["Join Gate (Name + Color + Join & Enable Audio)"]
    D["Friend Opens Invite Link"] --> E{"Room State Check"}
    E -->|"Invalid / Expired"| F["Error: Room Not Found"]
    E -->|"4 Players Already in Room"| G["Blocked: House Full"]
    E -->|"Game Already Started"| H["Blocked: Game in Progress"]
    E -->|"Returning Browser Token"| I["Auto-Reclaim Exact Seat"]
    E -->|"Open Slot (Lobby)"| C
    C -->|"Tap Join & Enable Audio"| J{"Mic Permission"}
    J -->|"Granted"| K["Enter Lobby (Live Audio Active)"]
    J -->|"Denied / No Mic"| L["Enter Lobby (Listen-Only + Audio Note)"]
```

**Key Rules & Edge Cases:**
- **Guest-only:** No login, no accounts.
- **Single gesture:** `"Join & Enable Audio"` satisfies mobile browser audio autoplay/mic rules.
- **Mic fallback:** Denied mic is not a blocker; player enters muted/listen-only with an indicator.
- **Strict browser-token reconnect:** Refreshing or reopening the link in the same browser automatically reclaims the exact seat (and Admin status only if within the 30-second handover grace period).

---

### Flow 2: Game Setup (Turn Order & Snake Draft)

```mermaid
flowchart TD
    A["Admin Clicks Start Game (3-4 Players)"] --> B["Turn-Order Dice Roll"]
    B -->|"Tie for Highest"| C["Tied Players Re-Roll"]
    C --> B
    B -->|"Unique Highest"| D["Set Clockwise Order (1..N)"]
    D --> E["Snake Draft Round 1 (1 -> 2 -> 3 -> 4)"]
    E --> F["Snake Draft Round 2 (4 -> 3 -> 2 -> 1)"]
    F --> G["Grant Starting Resources (Hexes Adjacent to 2nd Settlement)"]
    G --> H["Begin Turn 1 (Player 1 Production Phase)"]
```

**Key Rules & Edge Cases:**
- **Fixed 2D map:** Terrain hexes, number discs, and ports are fixed; players freely pick valid intersections/edges.
- **Raw tabletop feedback:** Clicking an invalid intersection/edge (e.g., Distance Rule violation) shows an inline error toast—no legal-spot highlights.

---

### Flow 3: Core Turn Loop & Trading

```mermaid
flowchart TD
    A["Start of Turn (Production Phase)"] --> B{"Optional: Play Dev Card?"}
    B -->|"Yes (e.g. Knight)"| C["Resolve Dev Card"]
    B -->|"No"| D["Roll Dice"]
    C --> D
    D -->|"Roll != 7"| E["Distribute Resources"]
    D -->|"Roll = 7"| F["Players >7 Cards Discard Half (Rounded Down)"]
    F --> G["Active Player Moves Robber"]
    G --> H["Pick Victim on Hex & Steal 1 Random Card (If Valid)"]
    E --> I["Action Phase (Any Order)"]
    H --> I
    I --> J["Build (Road / Settlement / City)"]
    I --> K["Buy or Play Dev Card (Max 1 Non-VP/Turn)"]
    I --> L["Bank / Port Trade (4:1, 3:1, 2:1)"]
    I --> M["Voice-First Player Trade (Live 2-Sided Exchange)"]
    I --> N["Undo (Reversible Builds Only)"]
    I --> O{"VPs >= 10 on Own Turn?"}
    O -->|"Yes"| P["Claim Victory Button Available"]
    P -->|"Click Claim Victory"| Q["Reveal Hidden VP Cards & End Game"]
    I --> R["End Turn"]
    R --> S["Next Active Player"]
```

**Key Rules & Edge Cases:**
- **Multi-step Undo stack:** Allowed for reversible builds within the current turn. Cleared immediately on any irreversible action: **dice roll, drawing a dev card, stealing a random card, playing Monopoly, confirmed player trade, or ending turn**.
- **Voice-first live card exchange:**
  1. Active player selects a trading partner.
  2. Both players edit their own offered cards in real time (both sides visible live).
  3. Any edit by either player resets both Accept/Confirm states.
  4. Executes atomically only when **both** click Accept/Confirm.
  5. Server blocks **0-for-X giveaways** and **same-resource swaps** (e.g., 3 ore for 1 ore).
- **Information visibility:** Opponents see only total resource count and unplayed dev card count. 7-discard types and robber steals are hidden from observers; Monopoly announces the resource type publicly without per-player transfer breakdown; hidden VP cards stay hidden until victory is claimed.

---

### Flow 4: Disconnects, Admin Controls, 30s Handover & Rematch

```mermaid
flowchart TD
    A["Player Disconnects"] --> B["Show Disconnected Indicator (Game Does NOT Auto-Pause)"]
    B --> C{"Was Disconnected Player Admin?"}
    C -->|"Yes"| D["Start 30s Admin Handover Grace Timer"]
    D -->|"Returns < 30s"| E["Reclaims Seat + Admin"]
    D -->|"30s Expires"| F["Admin Transfers to Next Player in Join Order"]
    C -->|"No"| G["Admin Chooses: Pause/Wait OR Resume Without Player"]
    F --> G
    G -->|"Pause"| H["Game Paused Overlay (Audio Stays Active)"]
    G -->|"Resume Without / Mid-Game Kick"| I{"Remaining Active Players"}
    I -->|"4 -> 3 Players"| J["Seat Frozen on Board (No Collect/Discard/Rob/Monopoly; Longest Route Breakable)"]
    I -->|"3 -> 2 Players"| K["Game Aborts Immediately (No Winner)"]
    J --> L["Removed Player Kicked From Audio & Active Game"]
    K --> M["Aborted End Screen -> Persistent Rematch Lobby"]
```

**Key Rules & Edge Cases:**
- **Mobile backgrounding:** Locking screen or backgrounding drops **audio only**—does not trigger a game disconnect.
- **Kicked/dropped players:** Disconnected from audio immediately and blocked from rejoining the active game, but **can rejoin the persistent lobby for a rematch**.

---

## 2. Screen Inventory (Desktop + Mobile)

### Primary Screens

| ID | Screen Name | Purpose | Key Elements & Actions | Desktop vs. Mobile Notes |
| :--- | :--- | :--- | :--- | :--- |
| **S1** | **Home / Create Room** | Entry point to start a room | App title, **"Create Room"** primary CTA, brief 1-line tabletop tagline | Centered single-card layout on both |
| **S2** | **Join Room Gate** | Guest onboarding + mobile audio gesture + access checks | Display Name input, 4-color Piece Picker (taken colors disabled), **"Join & Enable Audio"** CTA, mic-denied note; Blocked variants: **"House full"**, **"Game already started"**, **"Room not found"** | Centered card; keyboard-friendly on mobile |
| **S3** | **Room / Rematch Lobby** | Pre-game & post-game gathering space | Shareable Invite Link + Copy button, Player Roster (3–4 slots + color + Admin badge), **Admin:** `Start Game` (enabled at 3–4 players), `Kick` per player; Persistent Audio bar (Self Mute/Unmute + mic status) | Desktop: 2-column (roster + room info); Mobile: stacked vertical cards |
| **S4** | **Game Table — Setup** | Turn-order roll & snake-draft placement | Fixed 2D board, Setup banner (`"Roll for turn order"` / `"Player X: Place Settlement 1"`), Turn-order roll results, Player HUD strip, Audio Mute/Unmute | Desktop: full board visible; Mobile: pinch-to-zoom/pan board + compact top banner |
| **S5** | **Game Table — Active Game** | Main gameplay workspace | **Board:** Fixed 2D map (19 hexes, numbers, ports, 54 intersections, 72 edges, robber)<br>**Player HUD (3–4):** Name, color, VP (public only), resource count, dev card count, Longest Route / Largest Army badges, Disconnected/Frozen badge<br>**Local Hand:** Resource cards by type + unplayed Dev Cards<br>**Action Bar:** Roll Dice, Build (Road/Settlement/City), Buy Dev, Trade (Player / Bank-Port), Undo, End Turn, **Claim Victory** (when ≥10 VP on own turn)<br>**Utility:** Self Mute/Unmute, Admin Menu | **Desktop:** Board center, Opponent HUDs top/left, Hand & Actions bottom/right (no board zoom)<br>**Mobile:** Pinch-to-zoom/pan board, compact Opponent strip at top, collapsible/sticky Hand + Action tray at bottom |
| **S6** | **Game End / Aborted** | Victory reveal or 3→2 abort | **Victory:** Winner name, final VP breakdown (with hidden VP cards revealed), **"Return to Lobby (Rematch)"**<br>**Aborted:** `"Game ended — minimum 3 players required"`, **"Return to Lobby"**; Audio stays active | Centered summary card over dimmed table |

---

### Modals, Drawers & Overlays

| ID | Overlay Name | Trigger | Key Elements & Rules |
| :--- | :--- | :--- | :--- |
| **M1** | **7-Roll Discard** | Dice = 7 and player has `>7` resources | Shows exact count to discard (`floor(total / 2)`), `+`/`-` per resource, Confirm button; blocks other actions until resolved |
| **M2** | **Robber Victim Picker** | Active player moves robber to hex with ≥1 non-frozen opponent building | Lists eligible opponents on that hex (name + color + card count); tapping steals 1 random card |
| **M3** | **Live Player Trade** | Active player clicks Trade → chooses partner | **2-sided live panel:** Left = My Offer, Right = Partner Offer; both edit own side live; any edit resets both Accept toggles; server blocks 0-for-X and same-resource swaps; Cancel button |
| **M4** | **Bank / Port Trade** | Active player clicks Trade → Bank/Port | Shows available rates (`4:1`, plus unlocked `3:1` / `2:1` ports); pick Give resource(s) and Receive resource; Confirm |
| **M5** | **Dev Card Picker** | Player clicks an unplayed Dev Card | **Knight:** triggers robber move; **Road Building:** place 2 free roads; **Year of Plenty:** pick 2 resources; **Monopoly:** pick 1 resource type (publicly announced) |
| **M6** | **Admin Controls & Disconnects** | Admin opens menu or player disconnects | `Pause / Resume`, `Stop Game`, `Kick Player`; on disconnect: `Wait / Pause` vs. `Resume Without Player`; shows **30s Admin handover** countdown banner when Admin drops |
| **M7** | **Paused Game Overlay** | Admin pauses game | Full-table dimmed banner (`"Game Paused by Admin"`), disables board/turn actions while keeping live audio active |
| **M8** | **Tabletop Error Toast** | Illegal placement/action | Non-blocking toast (e.g., `"Too close to another settlement"`, `"Not enough resources"`); auto-dismisses |

---

## 3. Penpot Wireframing Strategy (Next Step)

To keep wireframing fast and avoid getting stuck:
1. **Two Breakpoint Columns in Penpot:**
   - **Desktop (`1440 × 900`)**: Fixed 2D board, zero zoom/scroll on the board.
   - **Mobile (`390 × 844`)**: Pinch-to-zoom/pan board canvas + compact top HUD + bottom action/hand drawer.
2. **Low-Fi Only:** Grayscale fills, simple labels, clear tap targets (especially for the 54 intersections & 72 edges on mobile).
3. **Prototype Links:** Connect `S1 → S2 → S3 → S4 → S5 → M3 (Trade) → S6 → S3 (Rematch)` so we can click through the full loop once before coding.
