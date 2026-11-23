# Configuration Guide ⚙️

All settings are stored in `plugins/ScheduledCommands/config.yml`.
After editing the file, run `/sched reload` to apply changes immediately without restarting the server.

---

## Global Settings (`settings`)

```yaml
settings:
  timezone: "Europe/Rome"
  permission: "scheduledcommands.admin"
```

| Option | Description | Default |
| :--- | :--- | :--- |
| `timezone` | IANA timezone ID (e.g. `Europe/Rome`, `UTC`, `America/New_York`) or `SYSTEM` to use the host machine's clock | `Europe/Rome` |
| `permission` | Permission required to run `/scheduledcommands` (`/sched`) | `scheduledcommands.admin` |

> **Tip:** Setting `timezone` explicitly (like `"Europe/Rome"`) ensures your commands always run at your local time even if your server host is located in another country or uses `UTC`.

---

## Scheduled Tasks (`scheduled-tasks`)

These tasks run at a **specific real-world clock time**.

```yaml
scheduled-tasks:
  daily-save:
    enabled: true
    time: "04:00"
    days: []
    commands:
      - "say [Auto] Daily world save in progress..."
      - "save-all"
```

| Key | Description | Format / Values |
| :--- | :--- | :--- |
| `enabled` | Turn this task on or off | `true` or `false` |
| `time` | 24-hour real-world clock time | `"HH:mm"` or `"HH:mm:ss"` (e.g. `"04:00"`, `"21:30:15"`) |
| `days` | Days of the week when the task should run (`[]` = every day) | `MONDAY`, `TUESDAY`, `WEDNESDAY`, `THURSDAY`, `FRIDAY`, `SATURDAY`, `SUNDAY` |
| `commands` | List of console commands executed in order | Strings without leading `/` (leading `/` is stripped automatically) |

---

## Interval Tasks (`interval-tasks`)

These tasks repeat cyclically at a **real-world duration** (unaffected by TPS).

```yaml
interval-tasks:
  vote-reminder:
    enabled: true
    interval: "20m"
    run-on-startup: false
    commands:
      - "say [Tip] Remember to vote for the server!"
```

| Key | Description | Format / Values |
| :--- | :--- | :--- |
| `enabled` | Turn this task on or off | `true` or `false` |
| `interval` | Time between executions using `d` (days), `h` (hours), `m` (minutes), `s` (seconds) | e.g. `"45s"`, `"20m"`, `"1h30m"`, `"2d"` |
| `run-on-startup` | Whether to run the commands once immediately when the server starts | `true` or `false` |
| `commands` | List of console commands executed in order | Strings without leading `/` |