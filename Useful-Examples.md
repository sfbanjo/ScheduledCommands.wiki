# Useful Examples

Here are some practical examples you can copy directly into your `plugins/ScheduledCommands/config.yml`.

---

## 1. Daily Server Restart with Warnings (04:00)

Warn players 5 minutes and 1 minute before shutting down the server cleanly at `04:00`:

```yaml
scheduled-tasks:
  restart-warning-5m:
    enabled: true
    time: "03:55"
    days: []
    commands:
      - "say [Server] Daily restart in 5 minutes!"

  restart-warning-1m:
    enabled: true
    time: "03:59"
    days: []
    commands:
      - "say [Server] Daily restart in 1 minute! Please find a safe spot."

  restart-now:
    enabled: true
    time: "04:00"
    days: []
    commands:
      - "say [Server] Restarting now..."
      - "save-all"
      - "stop"
```

---

## 2. Multiple Cyclic Tasks at Different Intervals

Run one announcement every **20 minutes** and another every **30 minutes** independently:

```yaml
interval-tasks:
  vote-tip:
    enabled: true
    interval: "20m"
    run-on-startup: false
    commands:
      - "say [Tip] Support the server by voting!"

  discord-tip:
    enabled: true
    interval: "30m"
    run-on-startup: false
    commands:
      - "say [Community] Join our Discord for events and news!"
```

---

## 3. Weekend-Only Event Announcement

Run a reminder only on **Saturday and Sunday** at `20:55`:

```yaml
scheduled-tasks:
  weekend-event:
    enabled: true
    time: "20:55"
    days:
      - SATURDAY
      - SUNDAY
    commands:
      - "say [Event] Weekend minigames start in 5 minutes!"
```

---

## 4. World Save Twice a Day (12:00 and 00:00)

```yaml
scheduled-tasks:
  noon-save:
    enabled: true
    time: "12:00"
    days: []
    commands:
      - "save-all"

  midnight-save:
    enabled: true
    time: "00:00"
    days: []
    commands:
      - "save-all"
```