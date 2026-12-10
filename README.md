## Pirate Crewtures

<p align="center">
  <img src="assets/cover.webp" alt="Pirate Crewtures cover art" width="760">
</p>

![Engine: Unity](https://img.shields.io/badge/Engine-Unity-222222?style=flat-square&logo=unity)
![Demo platform: Windows](https://img.shields.io/badge/Demo_platform-Windows-1769AA?style=flat-square)
![Genre: Hero shooter](https://img.shields.io/badge/Genre-Hero_Shooter-7850A8?style=flat-square)
![Playable demo: 3v3 LAN](https://img.shields.io/badge/Playable_demo-3v3_LAN-197F65?style=flat-square)
![Planned format: 5v5 online](https://img.shields.io/badge/Planned-5v5_Online-B65A19?style=flat-square)

**Pirate Crewtures** is a competitive third-person hero shooter with a treasure hunt inspired by Capture the Flag. The **Pirate Owls** and **Sea Wolves** each have a chest hidden near the opposing crew's ship. Both crews fight over a single map that reveals where the chests are buried.

## Gameplay and trailer

[![Watch the Pirate Crewtures trailer on YouTube](assets/gameplay.png)](https://www.youtube.com/watch?v=q5xxf3dq51A)

[▶ Watch the trailer on YouTube](https://www.youtube.com/watch?v=q5xxf3dq51A)

## Demo and full-game scope

| | Playable demo | Planned full game |
| --- | --- | --- |
| Match format | 3v3 | 5v5 |
| Multiplayer | Local area network (LAN) | Online multiplayer |
| Platform and infrastructure | Windows PC | Dedicated cloud servers and online matchmaking |

The demo focuses on the core **FIGHT** mode in one arena, with six playable character classes. The presentation targets **10–15-minute matches** for the planned 5v5 format. The technical design proposes AWS-hosted dedicated servers for the online game.

## How a match works

1. **Secure the map.** Only the crew that holds it can see the chest locations. If the map carrier goes down, either crew can pick it up.
2. **Recover your crew's chest.** Push into enemy territory and pick up your treasure.
3. **Escort the carrier home.** The carrier cannot shoot or use hiding spots, so the rest of the crew has to cover the return to the ship.

Bringing your chest back to your ship wins the match immediately. If neither crew delivers its chest before time runs out, the crew with the higher score wins.

## Meet the crews

| Pirate Owls | Sea Wolves |
| --- | --- |
| Captain | Captain |
| Artist | Gunner |
| Quartermaster | Musician |

Each class has its own weapon and special ability. The game design also calls for temporary power-ups and faction-specific hiding spots, including Owl Nests and Wolf Dens.

## PC controls

| Input | Action |
| --- | --- |
| W / A / S / D or arrow keys | Move |
| Mouse movement | Turn |
| Left mouse button | Shoot |
| Right mouse button | Interact |
| E or 0 | Reload |
| Shift | Run |
| Space | Use special ability |

## Credits

Developed by **Art in Code** for the **Online Game Design** course at the **University of Milan** during the 2025–2026 academic year.
