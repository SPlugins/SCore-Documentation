# EventsHandler

Class: `com.ssomar.score.events.EventsHandler`

`EventsHandler` is a singleton that registers all of SCore's Bukkit listeners when SCore starts up. When you are looking for where a SCore listener gets registered, or why one isn't active on a server, start here.

## Registering SCore's listeners

<div className="mermaid-block">

```mermaid
flowchart TD
  start["SCore.java onEnable()"]
  -->
  initLib["initLibPartOfSCore(this, this.getClassLoader())"]
  -->
  setPluginHolder["pluginHolder = plugin"]
  -->
  runSetup["EventsHandler.getInstance().setup(pluginHolder)"]
  -->
  runSetupEvents["setupEvents()"]
  -->
  registerAlways["Register the listeners that are always active"]
  -->
  registerConditional{"Check the server version, installed plugins and config"}
  --"if the condition passes"-->
  registerExtra["Register the conditional listener"]
```

</div>

### setup(Plugin main)
- Stores the plugin instance, then calls `setupEvents()`
- `main` is SCore's `pluginHolder`, so every listener is registered under the plugin that initialized SCore's library part

### setupEvents()
- Every listener is registered with `main.getServer().getPluginManager().registerEvents(listener, main)`
- Some listeners are singletons and are passed as `getInstance()` instead of a new instance

## Listeners that are always registered

| Listener | Package |
|---|---|
| `SecurityOPCommands` | `com.ssomar.score.commands.runnable.player.commands.sudoop` |
| `NoFallDamageListener` | `com.ssomar.score.events` |
| `DamageWithoutKnockbackListener` (singleton) | `com.ssomar.score.events` |
| `PlayerJoinListener` | `com.ssomar.score.events` |
| `PlayerQuitListener` | `com.ssomar.score.events` |
| `CommandsHandler` (singleton) | `com.ssomar.score.commands.runnable` |
| `KeepCustomFlyEvent` | `com.ssomar.score.events` |
| `XPBoostEvent` | `com.ssomar.score.commands.runnable.player.events` |
| `DisableFlyActivationEvent` | `com.ssomar.score.commands.runnable.player.events` |
| `PlaceholderLastDamageDealtEvent` (singleton) | `com.ssomar.score.events` |
| `OpenChestEvent` | `com.ssomar.score.commands.runnable.player.events` |
| `DamageResistanceEvent` | `com.ssomar.score.commands.runnable.player.events` |
| `DamageBoostEvent` | `com.ssomar.score.commands.runnable.player.events` |
| `CooldownsHandler` | `com.ssomar.score.features.custom.cooldowns` |
| `FixSpawnerPlaceListener` | `com.ssomar.score.events` |
| `RemoveProjectileHitBlockEvent` | `com.ssomar.score.events` |
| `RemoveCancelDamageEventMetadataTagEvent` | `com.ssomar.score.events` |
| `NewEditorInteractionsListener` | `com.ssomar.score.editor` |
| `CheckIfDamageIsPosssibleListener` (singleton) | `com.ssomar.score.events` |
| `OpenChestListener` | `com.ssomar.score.commands.runnable.player.commands.openchest` |
| `JoinQuitListener` | `com.ssomar.score.pack.listener` |
| `ScreenListener` | `com.ssomar.score.screen.internal` |
| `HubListener` | `com.ssomar.score.hub` |

## Listeners that are registered only under a condition

| Listener | Condition | Reason |
|---|---|---|
| `StunEvent` | `!SCore.is1v11Less()` | `EntityToggleGlideEvent` doesn't exist in 1.11 and older |
| `PlayerPickupListener` | `!SCore.is1v11Less()` | `EntityPickupItemEvent` doesn't exist in 1.11 and older. This is the listener that enforces [CANCEL_PICKUP](/docs/score/code_inspection/player_commands/CANCEL_PICKUP) |
| `McMMOXPBoostEvent` | `SCore.hasMcMMO` | mcMMO is installed |
| `DisableGlideActivationEvent` | `!SCore.is1v12Less()` | Server version |
| `FixJetsMinionsBlockBreakEvent` | `SCore.hasJetsMinions` | JetsMinions is installed |
| `EntitiesFromSpawnerListener` | `!SCore.is1v13Less()` and `GeneralConfig.getInstance().isEnableDetectionEntitiesFromSpawner()` | Server version, and spawner detection is enabled in SCore's config |
| `PlayerRideOnEntityManager` (singleton) | `SCore.is1v21v4Plus()` | Server version |
| `JobsAPI` | `Dependency.JOBS.isInstalled()` | Jobs is installed |
| `AuraSkillsLootDropListener` | `Dependency.AURA_SKILLS.isInstalled()` | Smelts the extra drops of AuraSkills abilities (e.g. Mining Luck) when an EI/EB command smelted the block |
| `EquipmentVisualManager` listeners | `SCore.hasProtocolLib && !SCore.is1v12Less()` | Registered through `EquipmentVisualManager.getInstance().registerListeners(main)`. Clears [EQUIPMENT_VISUAL_REPLACE](/docs/score/code_inspection/player_commands/EQUIPMENT_VISUAL_REPLACE) visuals when players quit or entities die or despawn |
| `ConfigPhasePackListener` | `SCore.is1v20v5Plus()` | Sends resource packs during `PlayerLinksSendEvent`, before the player joins the world, if the pack URL is already cached |

:::info
`ConfigPhasePackListener` is registered inside a `try/catch (Exception | Error e)`. If `PlayerLinksSendEvent` isn't available on the server, the error is ignored and the listener is skipped. `JoinQuitListener` is still registered either way.
:::

## Adding a new listener
- Add a `registerEvents(...)` line inside `setupEvents()`
- If the listener uses an event that doesn't exist on every supported version, or depends on another plugin, wrap it in the matching `SCore.is...()` or `Dependency...isInstalled()` check, like the conditional listeners above
