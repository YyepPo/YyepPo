## Enes Pacarizi

Gameplay programmer working in Unreal Engine 5 — C++ and Blueprints. I build the systems players feel: movement, weapons, abilities, inventory, and the replication underneath them. Two titles shipped on Steam.

Currently building gameplay and systems for an unannounced open-world survival game (UE5, Lyra, Gameplay Ability System).

[Portfolio](https://enes-pacarizi-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/enespa%C3%A7arizi) · enespaqarizi23@gmail.com

---

### Shipped

**[ASTRAL](https://store.steampowered.com/app/3571480/ASTRAL/)** — sci-fi FPS, Early Access on Steam

Built a ballistic projectile model with bullet drop and air resistance, sustaining 300+ simultaneous projectiles at minimal frame cost (validated in Unreal Insights). Implemented player movement — crouch, prone, mantling, automatic leaning. Balanced a weapon economy of 15+ weapons across 7 attachment categories.

**[War of Kosovo: 2033](https://store.steampowered.com/app/1569100/War_of_Kosovo_2033/)** — multiplayer FPS on Steam

Sole gameplay programmer on a multidisciplinary team. Owned gameplay and networking architecture for a server-authoritative multiplayer FPS. Shipped 3 game modes and a 4-class system. Cut network bandwidth ~30% through replication optimization.

---

### Code here

**[Data_Driven_Projectile](https://github.com/YyepPo/Data_Driven_Projectile)** — Projectile simulation without actors. A `UTickableWorldSubsystem` owns a struct array of live projectiles; collision runs on line traces, rendering on instanced static meshes. Thousands of projectiles at a fraction of the per-actor cost. Data assets drive speed, mass, and visuals.

**[UE5-NetDormancy-Demo](https://github.com/YyepPo/UE5-NetDormancy-Demo)** — Net dormancy as a replication cost control, with side-by-side profiling of the same actors with and without it enabled.

**[GAS](https://github.com/YyepPo/GAS)** — Data-driven ability framework on the Gameplay Ability System: modular abilities, a spendable attribute-point progression system, lock-on targeting with supporting camera behavior, and UI separated on an MVC pattern.

---

### Working with

Unreal Engine 5 · C++ · Blueprints · Gameplay Ability System · Lyra · Replication & networking · UMG / CommonUI · Unreal Insights · Data assets and data tables · Git · Perforce

BSc Computer Science — University of Business and Technology, Kosovo

Open to gameplay programming roles. Remote or relocation.
