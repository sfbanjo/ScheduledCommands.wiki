# Welcome to the ScheduledCommands Wiki! ⏰

**ScheduledCommands** is a lightweight **Paper / Purpur 26.3** plugin (Java 25) that runs console commands using **real-world clock times** and **real-world intervals**, completely independent of Minecraft server ticks or TPS.

---

## Why Real-World Time Matters

In Minecraft, standard plugin timers count **server ticks** (`20 ticks = 1 second`). If your server slows down to 17–18 TPS, a "30-minute" tick timer drifts and runs late.

**ScheduledCommands** checks your configured timezone's real clock (`java.time`) once per second:
- A `04:00` daily task runs at **04:00 real time** (including Daylight Saving Time changes!).
- A `20m` interval task runs every **20 real minutes**, even if the server lags.

---

## Documentation Pages

- **[[Configuration]]** — Full guide to `timezone`, `scheduled-tasks`, `interval-tasks`, and time formats.
- **[[Useful Examples]]** — Ready-to-copy recipes (daily restarts, vote announcements, weekend events).
- **[[Commands and Permissions]]** — Admin commands (`/sched`), aliases, and permission nodes.

---

## Quick Requirements

| Component | Requirement |
| :--- | :--- |
| Server Software | Paper or Purpur `26.3` |
| Java Version | Java `25` |
| Dependencies | None |