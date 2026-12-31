# Product Requirements Document (PRD) — Online Catan (v1)

- **Platform:** Web app (desktop and mobile browsers)
- **Game:** Catan — Base Game (Rules reference: [gameRulebook.pdf](file:///Users/nitish/Documents/Project/catanGame/Docs/Product/gameRulebook.pdf))
- **Status:** Finalized v1

---

## 1. Target Audience & Product Positioning

- **Target Audience:** Friends who already know how to play Catan. No onboarding or tutorial is required.
- **Core Concept:** A raw, physical-tabletop online Catan experience for 3–4 friends over live audio—where players negotiate, debate, think, and call each other out just like sitting around a table.
- **Why Players Use It:**
  1. Simple, focused experience
  2. Live audio chat built into the room
  3. Private shareable rooms with zero sign-up friction
  4. Sense of togetherness while playing remotely

---

## 2. Scope

### In Scope (v1)
1. Base Catan rules for **3–4 players** (per `gameRulebook.pdf`)
2. **Fixed 2D board map** (fixed terrain hexes, number discs, and ports; players choose starting positions)
3. **Private shareable rooms** (guest-only, no login)
4. **Admin controls** (start, pause, stop, kick, resume without dropped player)
5. **Live audio chat** (activated via **"Join & Enable Audio"** tap on entry; self mute/unmute)
6. **Voice-first trading with live card exchange UI** (plus bank/port trades)
7. **Undo** for reversible moves
8. **Persistent lobby & rematch** after game ends
9. **Desktop and mobile browser** support
10. Hosted live as the baseline for iterating with the AI development workflow / software factory

### Out of Scope (v1)
1. Random map generator
2. **3D map, desktop zoom in/out** *(simple pinch-to-zoom/pan IS allowed on mobile so the 54 intersections and 72 edges stay tappable)*
3. Text chat
4. Game log / transaction history (deferred to v2)
5. Leaderboards, accounts, matchmaking, rankings
6. Smart suggestions or legal-spot highlights
7. Turn timers
8. Character design / avatars (deferred to v2)
9. Spectators
10. 2-player mode (not part of base Catan rules)

---

## 3. Core User Flows

### 3.1 Entry, Room Management & Lobby
1. **Guest-only entry:** No login or account creation.
2. **Create room:** Creator gets a shareable room link (using an **unguessable room token**) and becomes the **Admin**.
3. **Join room:** Other players join via the shareable link, choose a **display name**, select a **piece color**, and tap **"Join & Enable Audio"** (single user gesture required for mobile browsers).
4. **Player count limits:**
   - A game can start with **3 or 4 players** (maximum **4**).
   - If a 5th person opens the link, display **"House full"** (no spectators).
   - Once the game starts, **no new players can join** mid-game. To add a new player, Admin must quit/end the game, let the player join in the lobby, and restart.
5. **Authoritative server & state persistence (v1):**
   - All rules validation, dice rolls, deck shuffles, and hidden hands are **server-authoritative** (clients never receive hidden state they are not permitted to see).
   - Active room/game state is **in-memory only** in v1 (server restarts wipe active rooms — acceptable for fast v1 prototyping).

### 3.2 Admin Controls & Disconnects
- **Admin capabilities:**
  - Select map (pre-selected fixed map in v1)
  - Start, pause, and stop the game
  - Kick players (**available both in the lobby and mid-game**)
  - On a player disconnect, choose to **wait/pause** for them or **resume without them**
- **Disconnect & pause behavior:**
  - The game **never auto-pauses** on a disconnect (Admin or non-Admin). Instead, show a disconnected indicator and wait for the Admin (or the new Admin after the 30-second grace period) to pause or resume without them.
- **Reconnection:**
  - **Strict browser token only** in v1: if a player refreshes or temporarily disconnects, reopening the link in the same browser automatically reclaims their exact seat (resources, settlements, roads, dev cards, turn state, and Admin status **only if returning within the 30-second grace period before handover**). There is no recovery fallback if browser storage is cleared or the player switches devices.
- **Dropped & kicked players:**
  - Once Admin resumes without a dropped player — or kicks a player mid-game — that player is **disconnected from audio immediately** and **cannot rejoin that active game**, but **can rejoin the persistent lobby for a rematch**.
  - Mid-game **Kick** behaves identically to "resume without": it freezes the seat in a **4 → 3** game, or **aborts/ends** the game in a **3 → 2** game.
  - In a **4 → 3 player** game, the dropped/kicked player's settlements, cities, and roads remain **frozen on the board** (blocking those spots):
    - Their turn is skipped and their hand stays frozen (no collecting, discarding on 7, getting robbed, or **Monopoly** draining).
    - The robber **can move onto a hex** with their building, with **no steal**.
    - Opponents **can still break their Longest Route** (the 2 VP tile transfers or returns to the supply per rulebook).
  - If active players drop to **2**, the game **aborts/ends** (no winner; base Catan requires 3–4 players).
- **Admin handover:**
  - If the Admin disconnects or explicitly leaves, Admin rights transfer to the **next player in joining sequence after a 30-second grace period**.

### 3.3 Game Setup
1. **Fixed board map:** Terrain hexes, number discs, and ports use the fixed layout (per rulebook p. 4). Players still freely choose valid starting intersections and edges.
2. **Turn order:** Determined by **dice roll at game start** (highest roll goes first; ties re-roll; clockwise thereafter).
3. **Initial placement:** Official **snake draft** (`1 → 2 → 3 → 4 → 4 → 3 → 2 → 1`). Each player places 2 settlements and 2 adjacent roads following the Distance Rule.
4. **Starting resources:** Players receive 1 matching resource card for each terrain hex adjacent to their **2nd settlement** (per rulebook p. 12).

### 3.4 Turn Loop & Rules Feedback
1. Production phase: Optionally play a dev card (per rulebook rules) → Roll dice → Collect resources (or resolve a 7).
2. Action phase (in any order):
   - Trade (with players, ports, or bank)
   - Build (road, settlement, city)
   - Buy a development card
   - Play a development card (max 1 non-VP dev card per turn, not bought this turn)
3. **Raw tabletop feedback:** No legal-spot highlights or smart suggestions. Clicking an illegal spot displays an error message.
4. **Undo:** **Multi-step Undo stack** within the current turn for reversible actions up until an irreversible action occurs. Actions that reveal hidden/random information or affect others' hands (**dice rolls, drawing a development card, stealing a random card, playing a Monopoly card, confirmed player trades, or ending the turn**) cannot be undone and clear the Undo stack.
5. **No turn timer** in v1.

### 3.5 Edge / Special Cases & Information Visibility (per rulebook)
- **Rolling a 7:** Players with >7 resource cards discard half (rounded down) → Active player moves the robber → Steals 1 random resource card from a player with a building on the target hex.
- **Longest Route & Largest Army:** Updated and transferred immediately per rulebook.
- **Development cards:** Hidden until played (VP cards revealed only when winning).
- **Information visibility (minimal table):** Opponents only see **total card counts** (resource card count and unplayed dev card count). Exact card types discarded on a 7 are **hidden** from opponents; for **Monopoly**, the announced resource type is public (while observers only see card-count changes, not an explicit per-player transfer breakdown); robber steals are visible only to the stealer and victim; hidden VP cards remain hidden (excluded from public VP totals) until victory is claimed.

### 3.6 Winning & Post-Game
1. When a player has **10 or more Victory Points (VPs)** on **their turn**, a manual **"Claim Victory"** button becomes available so they can Undo a build before ending the game. Clicking it reveals any hidden VP cards needed (per rulebook p. 10) and ends the game immediately. *(Reaching 10 VPs during another player's turn does not win until your own turn begins.)*
2. Show the **winner / game-end screen** (or an aborted/no-winner screen if active players dropped from 3 → 2).
3. The **lobby and live audio remain active** so players can discuss, celebrate, and start a **rematch** (dropped/kicked players from the finished game may rejoin the lobby).

---

## 4. Audio & Trading Experience

### 4.1 Audio Chat
- Audio activates via a single **"Join & Enable Audio"** tap when joining the room (satisfies mobile browser gesture rules) and remains active across lobby, active game, pause, and post-game.
- Keep v1 controls minimal: **self mute/unmute** (**no Admin mute** in v1).
- **No mic / denied permission fallback:** Not a hard blocker—players can still join and play (muted/listen-only), with a note/indicator that audio is the primary way to communicate.
- **Mobile backgrounding:** Backgrounding the app or locking the phone screen **drops audio only** (does **not** count as a game disconnect).
- **Dropped/kicked players:** Immediately disconnected from room audio when removed from an active game.

### 4.2 Player-to-Player Trading (Voice-First)
- There is **no trade offer board or recommendation UI**. Players pitch and negotiate freely over audio (anyone may propose verbally).
- **Executing a trade (card exchange):**
  1. Active player selects a **trading partner**.
  2. Both players add the cards they are offering/exchanging themselves; **both sides remain live-editable and visible in real time**.
  3. **Mutual consent:** Any edit by either player resets readiness; the exact swap shown executes atomically **only when BOTH players click Accept/Confirm**.
  4. **Rulebook p. 7 validation:** Server enforces trade restrictions — **no 0-for-X giveaways** and **no same-resource swaps** (e.g., 3 ore for 1 ore).
  5. Multiple sequential trades (with the same or different players) are allowed during a turn.
- **Bank & Port trades (4:1, 3:1, 2:1):** Executed directly with the supply per rulebook.

---

## 5. v1 Success Criteria

- A working v1 web app (desktop + mobile browser) is **hosted live**.
- Supports the end-to-end 3–4 player loop with guest rooms, live audio, trading, and rematch.
- Serves as the working foundation for establishing and iterating with the **AI development workflow / software factory**.

