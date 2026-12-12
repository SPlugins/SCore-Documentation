# CANCEL_PICKUP

Class: `com.ssomar.score.commands.runnable.player.commands.CancelPickup`

Prevents the receiver from picking up items for a set amount of time. It can block every item or only items of one material.

Template: `CANCEL_PICKUP time:200 material:STONE`

Aliases: `CANCEL_PICKUP`, `CANCELPICKUP`

## Command settings

| Setting | Index | Type | Default | Description |
|---|---|---|---|---|
| `time` | 0 | `Integer` | `200` | Duration in ticks (20 ticks = 1 second) |
| `material` | 1 | `Material` | `null` | If set, only items of this material are blocked. If not set, every item is blocked |

:::note
In the constructor, the `material` setting is stored in a variable named `color`. This is only a leftover variable name and has no effect on behavior.
:::

## Execute the command

```java
    @Override
    public void run(Player p, Player receiver, SCommandToExec sCommandToExec) {
        int time = (int) sCommandToExec.getSettingValue("time");
        Material material = (Material) sCommandToExec.getSettingValue("material");

        if(material != null) CommandsHandler.getInstance().addStopPickup(receiver, time, material);
        else CommandsHandler.getInstance().addStopPickup(receiver, time);
    }
```

### If `material` is set, block only that material

### Else, block every item

Go to: `com.ssomar.score.commands.runnable.CommandsHandler`

<hr/>

## addStopPickup(Player p, Integer delay)

Blocks every item pickup for the player.

### If the player is null, return

### Compute the end time in unix time milliseconds
- Multiply `delay` by 50 to convert ticks into milliseconds, then add it to the current time

### Store the end time in the `stopPickup` map (`Map<Player, Long>`)
- Running the command again overwrites the previous end time

### Schedule a task that removes the entry after `delay` ticks
- The task uses `stopPickup.remove(p, time)`, so it only removes the entry if it still holds **this** end time. If the command ran again in the meantime, the newer entry is kept

## addStopPickup(Player p, Integer delay, Material material)

Blocks pickups of a single material for the player.

### If the player is null, return

### Add the material to the player's list in the `stopPickupMaterial` map (`Map<Player, List<Material>>`)
- The list is a `CopyOnWriteArrayList`, so the same material can be added more than once

### Schedule a task that removes the material after `delay` ticks
- Only one occurrence is removed per task, so overlapping commands for the same material each expire on their own

:::info
Unlike the version for every item, the material version stores no end time. It relies only on the scheduled task to remove the material.
:::

<hr/>

## Cancelling the pickup event

Go to: `com.ssomar.score.events.PlayerPickupListener`

```java
    @EventHandler(priority = EventPriority.LOWEST, ignoreCancelled = true)
    public void PlayerPickupItemEvent(EntityPickupItemEvent e) {

        if (e.getEntity() instanceof Player) {
            Player p = (Player) e.getEntity();
            if (CommandsHandler.getInstance().hasStopPickup(p) || CommandsHandler.getInstance().hasStopPickup(p, e.getItem().getItemStack().getType())) e.setCancelled(true);
        }
    }
```

### If the entity picking up the item is a player, check both pickup blocks
- `hasStopPickup(p)`: returns `true` if the stored end time is still in the future. If the end time has passed, it removes the entry and returns `false`
- `hasStopPickup(p, material)`: returns `true` if the item's material is in the player's blocked list

### If either check returns true, cancel the `EntityPickupItemEvent`

:::info
`PlayerPickupListener` is registered by `com.ssomar.score.events.EventsHandler#setupEvents()` only on 1.12+ servers. See [EventsHandler](/docs/score/execution_flows/events_handler) for the registration flow.
:::

## Other usages
- `RunCommand` also calls `addStopPickup(player, 20)` when a command contains `ei giveslot`. This blocks the receiving player's pickups for 1 second
