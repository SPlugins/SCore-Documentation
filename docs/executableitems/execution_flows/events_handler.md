# EventsHandler

Class: `com.ssomar.executableitems.listeners.EventsHandler`

`EventsHandler` is a singleton that registers all of ExecutableItems' Bukkit listeners when the plugin starts up. When you are looking for where an ExecutableItems listener gets registered, or why one isn't active on a server, start here.

:::note
Don't confuse this class with SCore's `com.ssomar.score.events.EventsHandler`, which registers SCore's own listeners. See [SCore's EventsHandler](/docs/score/execution_flows/events_handler).
:::

## Registering ExecutableItems' listeners

<div className="mermaid-block">

```mermaid
flowchart TD
  start["ExecutableItems.java onEnable()"]
  -->
  runSetup["EventsHandler.getInstance().setup(this)"]
  -->
  runSetupEvents["setupEvents()"]
  -->
  registerAlways["Register the listeners that are always active"]
  -->
  registerConditional{"Check the server version, server software and installed plugins"}
  --"if the condition passes"-->
  registerExtra["Register the conditional listener"]
```

</div>

### setup(ExecutableItems main)
- Stores the plugin instance, then calls `setupEvents()`

### setupEvents()
- Gets the `PluginManager` once with `main.getServer().getPluginManager()`
- Every listener is registered with `pm.registerEvents(listener, main)`, except the PlotSquared listeners (see [below](#plotsquared-listeners))
- `PlayerDeath` and `ProjectileLaunchEvent` are singletons and are passed as `getInstance()` instead of a new instance

## Listeners that are always registered

| Listener | Package |
|---|---|
| `PlayerFirstJoin` | `com.ssomar.executableitems.listeners.player` |
| `SetListener` | `com.ssomar.executableitems.sets` |
| `PlayerDeath` (singleton) | `com.ssomar.executableitems.listeners` |
| `DropEvent` | `com.ssomar.executableitems.listeners` |
| `ResctrictionsEvt` | `com.ssomar.executableitems.listeners.restrictions` |
| `PlayerChangedWorldEvt` | `com.ssomar.executableitems.listeners` |
| `PlayerEvt` | `com.ssomar.executableitems.listeners.player` |
| `BlockEvt` | `com.ssomar.executableitems.listeners.block` |
| `EntityEvt` | `com.ssomar.executableitems.listeners.entity` |
| `AutoOwnerEvt` | `com.ssomar.executableitems.listeners.autoowner` |
| `ItemDamageEvent` | `com.ssomar.executableitems.listeners.restrictions` |
| `DelayConsumeAfterDeath` | `com.ssomar.executableitems.listeners` |
| `EditorInteractionsListener` | `com.ssomar.executableitems.editor` |

## Listeners that are registered only under a condition

| Listener | Package | Condition |
|---|---|---|
| `SetListenerModern` | `com.ssomar.executableitems.sets` | `!SCore.is1v13Less()` |
| `SetListenerPaperArmor` | `com.ssomar.executableitems.sets` | Paper's `PlayerArmorChangeEvent` exists (see [Sets: armor change detection](#sets-armor-change-detection)) |
| `JoinForTPackListener` | `com.ssomar.executableitems.listeners` | `SCore.is1v20v5Plus()` |
| `DropEventAbove1v12` | `com.ssomar.executableitems.listeners` | `!SCore.is1v12Less()` |
| `PlayerPickupLimit` | `com.ssomar.executableitems.listeners` | `!SCore.is1v11Less()` |
| `Restrictions1v8PlusEvents` | `com.ssomar.executableitems.listeners.restrictions` | `!SCore.is1v11Less()` |
| `AntiDupe` | `com.ssomar.executableitems.listeners.antidupe` | `!SCore.is1v11Less()` |
| `MultipleUsagesFuelEvent` | `com.ssomar.executableitems.listeners` | `!SCore.is1v11Less()` |
| `PlayerPickupLimit1v8` | `com.ssomar.executableitems.listeners` | `SCore.is1v11Less()` (replaces `PlayerPickupLimit`) |
| `Restrictions1v8Events` | `com.ssomar.executableitems.listeners.restrictions` | `SCore.is1v11Less()` (replaces `Restrictions1v8PlusEvents`) |
| `KeepNameInAnvilListener` | `com.ssomar.executableitems.listeners` | `!SCore.is1v8()` |
| `SmithingDefaultAttributesListener` | `com.ssomar.executableitems.listeners` | `SCore.is1v19Plus()` |
| `VillagerRestriction1v14PlusEvt` | `com.ssomar.executableitems.listeners.restrictions` | `!SCore.is1v13Less()` |
| `PlayerEnterPlotEventEI` | `com.ssomar.executableitems.listeners.player.plot` | `SCore.hasPlotSquared` |
| `PlayerLeavePlotEventEI` | `com.ssomar.executableitems.listeners.player.plot` | `SCore.hasPlotSquared` |
| `ProjectileLaunchEvent` (singleton) | `com.ssomar.executableitems.listeners.projectiles` | `SCore.isPaperOrFork() && !SCore.is1v12Less()` |
| `ProjectileLaunchEventPaper` | `com.ssomar.executableitems.listeners.projectiles` | `SCore.isPaperOrFork() && !SCore.is1v12Less()` |
| `ProjectileLaunchEventSpigot_trident_dupe_possible` | `com.ssomar.executableitems.listeners.projectiles` | Otherwise (Spigot, or Paper 1.12 and older) |

:::info
The drop and pickup listeners above are covered in more detail in [Processing Dropping and Picking up ExecutableItem ItemStacks](/docs/executableitems/execution_flows/processing_dropping_and_picking_up_items).
:::

## Sets: armor change detection

```java
        boolean paperArmorEvent = false;
        try {
            /* -Dexecutableitems.sets.simulateSpigot=true: test the Spigot path (no armor event) on a Paper server */
            if (Boolean.getBoolean("executableitems.sets.simulateSpigot")) throw new ClassNotFoundException();
            Class.forName("com.destroystokyo.paper.event.player.PlayerArmorChangeEvent");
            pm.registerEvents(new com.ssomar.executableitems.sets.SetListenerPaperArmor(), main);
            paperArmorEvent = true;
        } catch (Throwable ignored) {
            // Spigot: the sets rescan the armor every 2 seconds instead
        }
        com.ssomar.executableitems.sets.SetManager.getInstance().setArmorEventAvailable(paperArmorEvent);
```

### If Paper's `PlayerArmorChangeEvent` exists, register `SetListenerPaperArmor`

### Else (Spigot), skip it. Sets rescan the player's armor every 2 seconds instead

### Tell `SetManager` which of the two is in use through `setArmorEventAvailable(paperArmorEvent)`

:::tip
To test the Spigot path on a Paper server, start the server with the JVM flag `-Dexecutableitems.sets.simulateSpigot=true`. This forces the `catch` branch, so `SetListenerPaperArmor` isn't registered.
:::

## Projectile launch listeners

```java
        if (SCore.isPaperOrFork() && !SCore.is1v12Less()) {
            pm.registerEvents(ProjectileLaunchEvent.getInstance(), main);
            pm.registerEvents(new ProjectileLaunchEventPaper(), main);
        }
        else
            pm.registerEvents(new ProjectileLaunchEventSpigot_trident_dupe_possible(), main);
```

### If the server is Paper (or a fork) on 1.13+, register both Paper listeners
- `ProjectileLaunchEvent` handles bows and crossbows
- `ProjectileLaunchEventPaper` uses Paper's `PlayerLaunchProjectileEvent` and only handles projectiles that don't come from a bow or crossbow, including thrown tridents. It also helps prevent trident dupes
- The `is1v12Less()` check exists because `PlayerLaunchProjectileEvent` threw a `NoClassDefFoundError` when tested on Paper 1.12.2

### Else, register `ProjectileLaunchEventSpigot_trident_dupe_possible`
- It handles every projectile, whether from a bow, an arrow or an egg
- As its name says, it doesn't have the Paper listener's trident dupe protection

:::info
See [Processing Projectile Information for Activators](/docs/executableitems/execution_flows/processing_projectile_activators) for what these listeners do after they're registered.
:::

## PlotSquared listeners

```java
        if (SCore.hasPlotSquared) {
            new PlayerEnterPlotEventEI();
            new PlayerLeavePlotEventEI();
        }
```

These two aren't passed to `pm.registerEvents`. Each one registers itself with PlotSquared in its own constructor:

```java
    public PlayerEnterPlotEventEI() {
        PlotAPI api = new PlotAPI();
        api.registerListener(this);
    }
```

Their handlers use PlotSquared's `@Subscribe` instead of Bukkit's `@EventHandler`.

## Adding a new listener
- Add a `pm.registerEvents(...)` line inside `setupEvents()`
- If the listener uses an event that doesn't exist on every supported version or server software, or depends on another plugin, wrap it in the matching `SCore.is...()` or `SCore.has...` check, like the conditional listeners above
