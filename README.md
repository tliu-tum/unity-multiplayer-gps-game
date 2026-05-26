# Peekaboo

A real-time multiplayer mobile game built with Unity. Players take on one of three roles — **Ghost**, **Survivor**, or **Bomb Expert** — and use their physical GPS position to interact with each other in the real world. Ghosts infect Survivors by getting close enough; Bomb Experts place proximity bombs to eliminate players; Survivors win by outlasting everyone.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Game engine | Unity 2022.3.57f1 (LTS) |
| Language | C# |
| Real-time networking | Photon Fusion (state authority, networked properties, RPCs) |
| Backend / Auth | Azure PlayFab (authentication, user data, leaderboards, CloudScript) |
| Platform | Android (Unity Adaptive Performance — Google / Samsung) |
| Location | Unity `Input.location` GPS service; mock GPS in editor |

---

## Key Features

- **Real-time multiplayer state sync** via Photon Fusion — camps, infection status, and GPS positions are networked properties replicated to all clients
- **GPS-based proximity detection** — infection range and bomb detonation are calculated from real device coordinates (~49 m radius)
- **Three-role gameplay** — Ghost (infect), Survivor (evade), Bomb Expert (place bombs with a 5-second fuse)
- **Server-authoritative game results** — win/loss, coins, and EXP are applied via PlayFab CloudScript, preventing client-side cheating
- **Full social layer** — friend requests, leaderboards (win rate / wins / score), avatar and outfit customization, all persisted on PlayFab
- **Mock GPS for development** — editor builds automatically use Munich coordinates with per-player random offsets, so multiple clients can be tested on one machine

---

## Project Structure

```
Assets/
├── scripts/               # Core game logic — PlayerController, GameManager,
│                          #   InfectionScanner, Bomb, BombPlacer, GPSUploader
├── Database/
│   ├── Scripts/           # PlayFab backend — LoginManager, PlayFabData,
│   │                      #   LeaderboardManager, FriendListManager, ProfileManager,
│   │                      #   InventoryManager, AvatarManager, ...
│   └── Ingame_scripts/    # Network-aware in-game managers — RoomManager,
│                          #   GameResultManager
└── ArtAssets/
    └── Scripts/           # UI and audio — AudioManager, PopUpEasy, timers
```

---

## Setup & Running

### Prerequisites

- Unity **2022.3.57f1** (download via Unity Hub)
- A [Photon dashboard](https://dashboard.photon.network) account with a Fusion app — copy your **App ID**
- An [Azure PlayFab](https://developer.playfab.com) account with a configured title

### Steps

1. **Clone the repo**
   ```
   git clone <repo-url>
   cd Peekaboo
   ```

2. **Open in Unity Hub** — add the project and open it with Unity 2022.3.57f1

3. **Set your Photon App ID**
   Open `Assets/Database/Ingame_scripts/RoomManager.cs` and replace `YOUR_PHOTON_APP_ID_HERE` with your App ID from the Photon dashboard.

4. **Configure PlayFab**
   In the Unity Editor, go to **PlayFab → Editor Extensions** and enter your PlayFab Title ID. Configure your PlayFab CloudScript with the `ApplyGameResults` and `MutualRemoveFriend` functions.

5. **Build for Android** or **run in the editor**
   - Editor: mock GPS activates automatically (Munich area, random per-client offset). You can run multiple Editor instances to test multiplayer locally.
   - Android: build via `File → Build Settings → Android`. GPS permission is requested at runtime.

---

## Known Limitations / Status

This is a **university prototype** built over one semester as a team project (see [ArkeanEon/Peekaboo](https://github.com/ArkeanEon/Peekaboo) for team assets).

- Passwords are cached in `PlayerPrefs` for convenience — not suitable for production (see `LoginManager.cs` TODO)
- `ServerCommunicator.cs` contains a placeholder REST endpoint that was not deployed
- No automated tests; all testing was done by running multiple client instances side-by-side
- Host migration is not implemented — if the host disconnects, the session ends
