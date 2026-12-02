# Galaxy Wars: Unity Remake

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logoColor=white)
![Unity](https://img.shields.io/badge/Unity_2022.3-000000?style=flat-square&logo=unity&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

Unity remake of my first game, a space arcade game with upgrades and bosses.

> [!NOTE]
> Unfinished side project from 2024. The game is playable, but not finished, and I will not continue it in this repository.

---

## About

Galaxy Wars was my first game, written in Java Swing ([original](https://github.com/MrXMrQ/Galaxy-Wars)). A year later I rebuilt it in Unity to see how far the same idea could go with a real engine. You fly through asteroid fields, collect coins and items, upgrade your ship and fight bosses.

**Series:** [Comet Cruise](https://github.com/MrXMrQ/Comet-Cruise) (2023) → [Galaxy Wars](https://github.com/MrXMrQ/Galaxy-Wars) (2023) → **Galaxy Wars Remake (2024)**

---

## Features

- Asteroid dodging gameplay
- Items with power ups and temporary shields
- Coins and a card based shop for upgrades, weapons and abilities
- Abilities: dash, clone and turret
- Different projectile types: default, round shot, multi shot, bomb
- Boss fights with their own move sets (dash, rapid fire, triple shot)
- Save system

---

## Tech

C# · Unity 2022.3 LTS (2022.3.37f1) · LeanTween · TextMesh Pro

---

## Getting Started

→ Download the latest build from the [Releases](../../releases) page

Or from source:

1. Clone the repository
2. Open it in Unity Hub with Unity 2022.3.37f1
3. Press Play in the editor or build for your platform

→ Controls: WASD to move

---

## Project Structure

```
Assets/Scripts/Asteroids/     asteroids, fabricator, projectile types
Assets/Scripts/Bosses/        boss logic, move sets, health bar
Assets/Scripts/Collectables/  items and cooldown slots
Assets/Scripts/Player/        movement, health, abilities
Assets/Scripts/Shop/          shop cards for upgrades, weapons, abilities
Assets/Scripts/Save System/   saving progress
```

---

## Status

| Area | State | Note |
|---|---|---|
| Core gameplay, items, upgrades | ✓ Done | |
| Boss fights | ✓ Done | Three move sets |
| New levels and environments | ✗ Not done | Was planned |
| More weapon types | ✗ Not done | Was planned |
| Development | ✗ Stopped | Last update August 2024, no further work in this repo |

---

## Screenshots

<p align="center">
  <img src="docs/gameplay.gif" alt="Gameplay with triple shot" width="49%">
  <img src="docs/boss.gif" alt="Boss fight against the Outlaw Sheriff" width="49%">
</p>

| Main menu | Gameplay |
|---|---|
| ![Main menu](docs/menu.png) | ![Gameplay](docs/gameplay.png) |
| **Boss fight** | **Shop** |
| ![Boss fight](docs/boss.png) | ![Shop](docs/shop.png) |

---

## Credits

- [LeanTween](https://github.com/dentedpixel/LeanTween) by Dented Pixel (MIT)

---

## License

[MIT](LICENSE) © 2024 MrXMrQ
