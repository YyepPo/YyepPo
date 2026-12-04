# Enes Pacarizi

**Gameplay Programmer · Unreal Engine 5 · C++**

I build the systems players feel: ballistics and weapons, movement, inventory, enemy AI, and the replication that makes them hold up in multiplayer. ASTRAL is out in Early Access on Steam, and War of Kosovo 2033, where I was the only programmer, is in development.

**Now:** freelance gameplay systems programmer on an unannounced third-person survival game (UE5, Lyra, Gameplay Ability System), building the grid inventory, equipment, crafting, merchant trading and zombie AI.

Open to gameplay programming roles · Based in Kosovo

[Portfolio](https://enes-pacarizi-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/enespacarizi/) · enespaqarizi23@gmail.com

---


### Games

**ASTRAL** · competitive sci-fi shooter · Steam Early Access<br>
Gameplay systems programmer, team of 5 (Oct 2024 - Feb 2026). Built the ballistic projectile system, the weapon and attachment framework, movement (crouch, prone, mantling, leaning) and droid and mech combat AI.<br>
[Steam](https://store.steampowered.com/app/3571480/ASTRAL/) · [Case study](https://enes-pacarizi-portfolio.vercel.app/projects/project-astral/)

**War of Kosovo 2033** · multiplayer FPS set in a rebuilt Prizren · in development<br>
Sole gameplay programmer, team of 3 (Nov 2023 - Feb 2025). Owned the whole codebase: combat, movement, game modes, networking and lag compensation.<br>
[Steam](https://store.steampowered.com/app/1569100/War_of_Kosovo_2033/) · [Case study](https://enes-pacarizi-portfolio.vercel.app/projects/project-wok/)

**Unannounced third-person survival game** · freelance · May 2026 - present<br>
Grid inventory, equipment, crafting, merchant trading and zombie AI in C++ on Lyra and GAS. Item changes are validated by the server, with automated tests for the inventory, trading and zombie AI.<br>
[Case study](https://enes-pacarizi-portfolio.vercel.app/projects/survival-systems/)

### Open source (read the code)

| Project | What it is | Highlight |
|---|---|---|
| [Data_Driven_Projectile](https://github.com/YyepPo/Data_Driven_Projectile) | UE5 plugin: all bullets run through one manager subsystem instead of one Actor each | 300+ bullets, 1 draw call, 29 ★ |
| [UE5-NetDormancy-Demo](https://github.com/YyepPo/UE5-NetDormancy-Demo) | Side-by-side test of idle replicated actors with and without Net Dormancy, measured in the Network Profiler | 15 ms to 0.13 ms |
| [MulticlientTCPServer](https://github.com/YyepPo/MulticlientTCPServer) | Multi-client chat server in C++17 on raw POSIX sockets: length-prefixed framing, thread per client, clean shutdown | Unit and end-to-end tests, CI under ASan, UBSan and TSan |
| [GAS (Aurora)](https://github.com/YyepPo/GAS) | UE5 action RPG built on the Gameplay Ability System: attributes, effects, damage execution, AI with its own abilities | Full GAS pipeline in C++ |

[![CI](https://github.com/YyepPo/MulticlientTCPServer/actions/workflows/ci.yml/badge.svg)](https://github.com/YyepPo/MulticlientTCPServer/actions/workflows/ci.yml)

### Systems with video breakdowns

| System | What it does |
|---|---|
| [Mass Entity Projectile System](https://enes-pacarizi-portfolio.vercel.app/projects/mass-entity-projectile/) | Every bullet is an ECS entity: 10,000 at once, closed-form ballistics, homing missiles as a data trait |
| [Replicated Destruction System](https://enes-pacarizi-portfolio.vercel.app/projects/replicated-destruction-system/) | Walls break in steps, only changed pieces replicate, a house collapses the same way for every player |
| [Conquest Game Mode](https://enes-pacarizi-portfolio.vercel.app/projects/conquest-game-mode/) | Networked capture points, respawns, team scoring and a minimap with no second render pass |
| [Team, Squad & Chat](https://enes-pacarizi-portfolio.vercel.app/projects/team-squad-chat-system/) | Squads formed mid-match, three chat channels, only changes sent over the network |
| [Interaction System](https://enes-pacarizi-portfolio.vercel.app/projects/interaction-system/) | Look, see the options, act; new interaction types and rules added without touching the core |

---

**Tools:** C++ · Unreal Engine 5 · Gameplay Ability System · Lyra · Mass Entity · Replication · CommonUI / UMG · Behavior Trees · Unreal Insights · Perforce · Git
