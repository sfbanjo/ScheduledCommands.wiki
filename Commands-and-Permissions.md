# Commands and Permissions

Main command: `/scheduledcommands`  
Aliases: `/sched`, `/scmd`

---

## Commands

| Command | Description | Executable From |
| :--- | :--- | :--- |
| `/sched list` | Lists all enabled tasks with next run time and remaining countdown | Player / Console |
| `/sched time` | Shows the current real-world date, time, and configured timezone | Player / Console |
| `/sched run <task>` | Immediately executes a task's commands (great for testing) | Player / Console |
| `/sched reload` | Reloads `config.yml` and recalculates all schedules without restarting | Player / Console |
| `/sched help` | Shows the command help overview | Player / Console |

---

## Permissions

| Permission | Description | Default |
| :--- | :--- | :--- |
| `scheduledcommands.admin` | Grants access to all `/sched` subcommands | OP / Console |

> You can customize this permission node in `config.yml` under `settings.permission`.