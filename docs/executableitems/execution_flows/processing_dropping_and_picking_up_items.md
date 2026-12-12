# Processing Dropping and Picking up ExecutableItem ItemStacks

This page documents how ExecutableItems handles an ExecutableItem ItemStack when it is dropped and when it is picked up.

## Dropping ExecutableItem ItemStacks

References:
- `com.ssomar.executableitems.listeners.DropEvent`
- `com.ssomar.executableitems.listeners.DropEventAbove1v12`
- `com.ssomar.executableitems.listeners.restrictions.ResctrictionsEvt#onPlayerDropItemEvent`
- `com.ssomar.score.events.EventsHandler`

## Picking up ExecutableItem ItemStacks

References:
- `com.ssomar.executableitems.listeners.PlayerPickupLimit`
- `com.ssomar.executableitems.listeners.PlayerPickupLimit1v8`
- `com.ssomar.executableitems.listeners.restrictions.Restrictions1v8Events`
<br/>
- `com.ssomar.executableitems.listeners.PlayerPickupLimit1v8#onPickup`
- `com.ssomar.executableitems.listeners.PlayerPickupLimit1v8#onInvTransfer`

## Registering Needed Event Listeners for ItemStack Pickups

<div className="mermaid-block">

:::info
`PlayerPickupItemEvent` is deprecated starting from 1.12, which led to the usage of `EntityPickupItemEvent` for 1.12 and above.
::: 

```mermaid
flowchart TD
    EventsHandlerRegisteringEvents{"EventsHandler registering `PlayerPickupLimit`/`PlayerPickupLimit1v8`
    <a href='/SCore-Documentation/docs/executableitems/execution_flows/events_handler'>Click here for more information</a>"}


    EventsHandlerRegisteringEvents -- "if server is 1.12+" --> RegisterPlayerPickupLimit["Register `PlayerPickupLimit`"]
    EventsHandlerRegisteringEvents -- "if server is 1.11 or below" --> RegisterPlayerPickupLimit1v8["Register `PlayerPickupLimit1v8`"]

    usesInventoryClickEvent["Uses `InventoryClickEvent`"]
    usesPlayerPickupItemEvent["Uses `PlayerPickupItemEvent`"]
    usesEntityPickupItemEvent["Uses `EntityPickupItemEvent`"]

    RegisterPlayerPickupLimit --> usesEntityPickupItemEvent --> onPickupMethod
    RegisterPlayerPickupLimit --> usesInventoryClickEvent --> onInvTransferMethod


    RegisterPlayerPickupLimit1v8 --> usesPlayerPickupItemEvent --> onPickupMethod
    RegisterPlayerPickupLimit1v8 --> usesInventoryClickEvent --> onInvTransferMethod

    onPickupMethod(["`onPickup()`"])

    onInvTransferMethod(["`onInvTransfer()`"])
```

</div>

### `onPickup()` Execution

<div className="mermaid-block">

| Color | Section | What it does |
|---|---|---|
| <span className="legend-swatch legend-swatch--node" style={{background: '#16a34a', borderColor: '#14532d'}} /> | Start node | Where the method (or an iteration) begins |
| <span className="legend-swatch legend-swatch--node" style={{background: '#dc2626', borderColor: '#7f1d1d'}} /> | End node | Where the method finishes or returns early |
| <span className="legend-swatch" style={{background: '#ef444420', borderColor: '#ef4444'}} /> | Guard | Stops right away if `CANCEL_PICKUP` blocks the player from picking up items |
| <span className="legend-swatch" style={{background: '#64748b20', borderColor: '#64748b'}} /> | Setup | Counts how many items are in the ground stack (WildStacker aware) |
| <span className="legend-swatch" style={{background: '#3b82f610', borderColor: '#3b82f6'}} /> | Per-item loop | Handles the stack one item at a time |
| <span className="legend-swatch" style={{background: '#06b6d420', borderColor: '#06b6d4'}} /> | Build a single-item copy | Clones the stack as 1 item and checks that it's an EI |
| <span className="legend-swatch" style={{background: '#f59e0b20', borderColor: '#f59e0b'}} /> | Pickup limit check | Leaves the item on the ground if the player already holds `pickupLimit` EIs |
| <span className="legend-swatch" style={{background: '#f59e0b20', borderColor: '#d97706', borderStyle: 'dashed'}} /> | Inventory count loop | Adds up the EIs already in the player's inventory |
| <span className="legend-swatch" style={{background: '#a855f720', borderColor: '#a855f7'}} /> | Prepare the activator context | Guesses the target slot and builds the `EventInfo` |
| <span className="legend-swatch" style={{background: '#ec489920', borderColor: '#ec4899'}} /> | `PLAYER_PICKUP_THE_EI` activators | Runs the pickup activators, which can delete or cancel the item |
| <span className="legend-swatch" style={{background: '#14b8a620', borderColor: '#14b8a6'}} /> | Item enter inventory activators | Runs the activators for an EI entering the inventory |
| <span className="legend-swatch" style={{background: '#22c55e20', borderColor: '#22c55e'}} /> | Give the item | Adds the item to the inventory and logs it to CoreProtect |
| <span className="legend-swatch" style={{background: '#8b5cf620', borderColor: '#8b5cf6'}} /> | Wrap up | Plays the pickup sound and cancels the vanilla pickup |
| <span className="legend-swatch" style={{background: '#84cc1620', borderColor: '#84cc16'}} /> | Update the item on the ground | Removes the ground item and drops any leftovers |

```mermaid
%%{init: {"flowchart": {"subGraphTitleMargin": {"top": 0, "bottom": 60}}}}%%
flowchart TD
    startOfGraph(["Start of Graph<br/><i>Example: a player walks over a dropped stack of 5 EIs</i>"]) --> guardStopPickup

    subgraph guardStopPickup["Guard: is this player blocked from picking up items?"]
        endCodeIfCancelled{"Is picking up cancelled by `CANCEL_PICKUP`?<br/><i>e.g. an activator ran `CANCEL_PICKUP time:200` on this player</i><br/><a href='/SCore-Documentation/docs/score/code_inspection/player_commands/CANCEL_PICKUP'>Click here for more information</a>"}
        endCodeIfCancelled -- "true" --> cancelAndReturn(["Cancel the event and finish the method<br/><i>the stack stays on the ground</i>"])
    end

    endCodeIfCancelled -- "false" --> setupQuantities

    subgraph setupQuantities["Setup: count how many items are on the ground"]
        assembleInformation["Init and Declare variables for the event ItemStack and the event player's inventory<br/><i>`pickup = false`, `quantityCanceled = 0`, `quantityDeleted = 0`</i>"]
        --> saveInitialQuantity["Save the initial quantity value from `getAmount()` into `quantity` and `initialQuantity`<br/><i>e.g. `5` for a stack of 5</i>"]
        --> serverHasWildStacker{"Does the server have WildStacker installed?"}

        serverHasWildStacker -- "true" --> useWildStackerAPIForValue["Overwrite `quantity` with `WildStackerAPI.getItemAmount(itemForm)`<br/><i>WildStacker merges ground items, so the real amount can be bigger than `getAmount()`</i>"]
        serverHasWildStacker -- "false" --> getAmountNormally["Keep `quantity` from `getAmount()`"]
    end

    useWildStackerAPIForValue --> initialQuantityIteration
    getAmountNormally --> initialQuantityIteration

    subgraph initialQuantityIteration["Per-item loop: repeats `initialQuantity` times, handling the stack one item at a time"]
        spacer[" "]:::hidden

        startOfLogic(["Start of iteration"]) --> validateItem

        subgraph validateItem["Build a single-item copy of the stack"]
            cloneItemFromEvent["Use `clone()` to store a clone of the event's ItemStack into a variable"]
            --> setCloneQuantityToOne["Set the cloned ItemStack amount to `1`<br/><i>each item runs its own activators</i>"]
            --> createExecutableItemObject["Create a new ExecutableItemObject using the cloned ItemStack"]
            --> isEIValid{"Is the ExecutableItemObject valid?<br/><i>i.e. is it really an EI</i>"}
        end

        isEIValid -- "true" --> pickupLimitCheck

        subgraph pickupLimitCheck["Pickup limit check: stop the player from holding too many EIs"]
            getEIPickupLimit["Set `cpt` to `0` and get the `pickupLimit` value from the ExecutableItems general config (Default: 100k)<br/><i>`cpt` = how many EIs the player already has</i>"]
            --> ifCursorCondition{"Is the item on the cursor<br/>not null and a valid EI?"}
            ifCursorCondition -- "true" --> setValueToVariable["Set `cpt` <br/>value to `1`"] --> ifLimitIsNotNegativeOne
            ifCursorCondition -- "false" --> ifLimitIsNotNegativeOne

            ifLimitIsNotNegativeOne{"Is `limit` not `-1`?<br/><i>`-1` turns the limit off</i>"}
            ifLimitIsNotNegativeOne -- "true" --> iterationThroughInventory

            subgraph iterationThroughInventory["ItemStack for loop through `playerInventory.getContents()`"]
                nullAndValidCheck{"Is the iterated `ItemStack` not null and a valid `ExecutableItemObject`?"} -- "true" --> addToCPT["Add the iterated `ItemStack`'s amount to `cpt`<br/><i>e.g. a slot with 16 EIs adds 16</i>"]
            end

            iterationThroughInventory --> isLimitReached{"Is `cpt >= limit`?"}
            isLimitReached -- "true" --> incrementCanceled["Increment `quantityCanceled`<br/><i>this item stays on the ground</i>"]
        end

        ifLimitIsNotNegativeOne -- "false" --> findTargetSlot
        isLimitReached -- "false" --> findTargetSlot

        subgraph prepareEvent["Prepare the activator context"]
            findTargetSlot["Set the target slot to `playerInventory.firstEmpty()`, but prefer the first slot with a similar ItemStack that is not full yet (`allQtyNotCheck()`)<br/><i>a guess of where the item will land, marked 'Not correct but temporary' in the code</i>"]
            --> buildEventInfo["Create an `EventInfo` from the event with the player, main hand set to `true` and the target slot<br/><i>what the activator's commands and conditions see (player, slot, ...)</i>"]
        end

        buildEventInfo --> loopActivators

        subgraph loopActivators["Run `PLAYER_PICKUP_THE_EI` activators: for loop through the EI's activators"]
            isPickupActivator{"Is the activator's option `PLAYER_PICKUP_THE_EI`?"}
            isPickupActivator -- "true" --> runActivator["Run the activator with `runWithException(ei, eInfo)`<br/><i>e.g. its commands run, it may use up or cancel the item</i>"]
            --> isDeletedByActivator{"Did the cloned ItemStack become `AIR`?<br/><i>e.g. the activator has usage that consumed the item</i>"}
            isDeletedByActivator -- "true" --> incrementDeleted1["Increment `quantityDeleted` and flag as canceled/deleted"]
            isDeletedByActivator -- "false" --> isCancelledByActivator{"Is the event cancelled?<br/><i>it's the same event on every iteration, so it stays cancelled for later items</i>"}
            isCancelledByActivator -- "true" --> incrementCanceled2["Increment `quantityCanceled` and flag as canceled/deleted"]
        end

        loopActivators --> isFlagged{"Was the item flagged as canceled/deleted?"}
        isFlagged -- "false" --> enterInventory

        subgraph enterInventory["Run the item enter inventory activators"]
            runEnterEvent["Run them via `ItemEnterInventoryListener#activeItemEnterInventory()`<br/><i>same as when an EI enters the inventory in any other way</i>"]
            --> isDeletedByEnter{"Did the cloned ItemStack become `AIR`?"}
            isDeletedByEnter -- "true" --> incrementDeleted2["Increment `quantityDeleted`"]
        end

        isDeletedByEnter -- "false" --> giveItem

        subgraph giveItem["Give the item to the player"]
            addToInventory["Add the cloned ItemStack to the player's inventory with `addItem()`"]
            --> logCoreProtect["Log the pickup to CoreProtect if the server has it installed<br/><i>so staff can see who picked up what</i>"]
            --> setPickupTrue["Set `pickup` to `true`"]
            --> wasFullyGiven{"Did the ItemStack fully fit in the inventory?"}
            wasFullyGiven -- "true" --> decrementQuantity["Decrement `quantity`<br/><i>one less item left on the ground</i>"]
        end

        incrementCanceled --> nextIteration
        isFlagged -- "true" --> nextIteration
        incrementDeleted2 --> nextIteration
        decrementQuantity --> nextIteration
        wasFullyGiven -- "false" --> nextIteration

        nextIteration(["Next iteration"])
        nextIteration -. "repeat for the next item" .-> startOfLogic
    end

    isEIValid -- "false" --> returnEarly(["Return from the method without cancelling the event<br/><i>not an EI, so vanilla pickup happens</i>"])

    initialQuantityIteration -- "after the loop finishes" --> wrapUp

    subgraph wrapUp["Wrap up: replace the vanilla pickup with the result of the loop"]
        wasPickedUp{"Is `pickup` true?<br/><i>at least one item was given</i>"}
        wasPickedUp -- "true" --> playSound["Play the `ITEM_PICKUP` sound at the player's location<br/><i>vanilla's sound won't play since the event gets cancelled</i>"] --> cancelEvent
        wasPickedUp -- "false" --> cancelEvent

        cancelEvent["Cancel the event<br/><i>the items were already added by hand above</i>"] --> allCanceled{"Is `initialQuantity == quantityCanceled`?"}
    end

    allCanceled -- "true" --> endAllCanceled(["Finish the method<br/><i>the item stays on the ground, no pickup animation</i>"])
    allCanceled -- "false" --> updateGroundItem

    subgraph updateGroundItem["Update the item on the ground"]
        computeFinalDrop["Compute `finalQuantityDrop = quantity - quantityDeleted`<br/><i>e.g. 5 on the ground, 3 given, 1 deleted: 5 - 3 - 1 = 1</i>"]
        --> removeGroundItem["Remove the item entity from the ground"]
        --> isFinalDropZero{"Is `finalQuantityDrop` `0`?"}
        isFinalDropZero -- "false" --> dropRemaining["Set the ItemStack amount to `finalQuantityDrop` and drop it at the player's location<br/><i>leftovers, e.g. items over the limit or that didn't fit</i>"]
    end

    isFinalDropZero -- "true" --> endOfGraph(["End of Graph"])
    dropRemaining --> endOfGraph

    classDef hidden fill:none,stroke:none,color:transparent;
    classDef startNode fill:#16a34a,stroke:#14532d,stroke-width:3px,color:#ffffff,font-weight:bold;
    class startOfGraph,startOfLogic startNode;
    classDef endNode fill:#dc2626,stroke:#7f1d1d,stroke-width:3px,color:#ffffff,font-weight:bold;
    class cancelAndReturn,returnEarly,endAllCanceled,endOfGraph endNode;

    style guardStopPickup fill:#ef444420,stroke:#ef4444,stroke-width:2px
    style setupQuantities fill:#64748b20,stroke:#64748b,stroke-width:2px
    style initialQuantityIteration fill:#3b82f610,stroke:#3b82f6,stroke-width:2px
    style validateItem fill:#06b6d420,stroke:#06b6d4,stroke-width:2px
    style pickupLimitCheck fill:#f59e0b20,stroke:#f59e0b,stroke-width:2px
    style iterationThroughInventory fill:#f59e0b20,stroke:#d97706,stroke-width:1px,stroke-dasharray:4 3
    style prepareEvent fill:#a855f720,stroke:#a855f7,stroke-width:2px
    style loopActivators fill:#ec489920,stroke:#ec4899,stroke-width:2px
    style enterInventory fill:#14b8a620,stroke:#14b8a6,stroke-width:2px
    style giveItem fill:#22c55e20,stroke:#22c55e,stroke-width:2px
    style wrapUp fill:#8b5cf620,stroke:#8b5cf6,stroke-width:2px
    style updateGroundItem fill:#84cc1620,stroke:#84cc16,stroke-width:2px
```

</div>

### `onInvTransfer()` Execution

<div className="mermaid-block">

| Color | Section | What it does |
|---|---|---|
| <span className="legend-swatch legend-swatch--node" style={{background: '#16a34a', borderColor: '#14532d'}} /> | Start node | Where the method begins |
| <span className="legend-swatch legend-swatch--node" style={{background: '#dc2626', borderColor: '#7f1d1d'}} /> | End node | Where the method finishes or returns early |
| <span className="legend-swatch" style={{background: '#ef444420', borderColor: '#ef4444'}} /> | Guard | Stops if the click can't be checked (custom inventory, not a player, clicked outside) |
| <span className="legend-swatch" style={{background: '#06b6d420', borderColor: '#06b6d4'}} /> | Find the ItemStack being moved | Picks the clicked or hotbar item and checks that it's an EI |
| <span className="legend-swatch" style={{background: '#64748b20', borderColor: '#64748b'}} /> | Direction check | Only goes on when the click is in a non-player inventory (chest, furnace, ...) |
| <span className="legend-swatch" style={{background: '#f59e0b20', borderColor: '#f59e0b'}} /> | Pickup limit check | Checks whether moving the item would put the player over `pickupLimit` EIs |
| <span className="legend-swatch" style={{background: '#f59e0b20', borderColor: '#d97706', borderStyle: 'dashed'}} /> | Inventory count loop | Adds up the EIs already in the player's inventory |
| <span className="legend-swatch" style={{background: '#8b5cf620', borderColor: '#8b5cf6'}} /> | Block the transfer | Cancels the click and sends the pickup limit message |

```mermaid
flowchart TD
    startOfGraph(["Start of Graph<br/><i>Example: a player shift-clicks a stack of EIs out of a chest</i>"]) --> guardClick

    subgraph guardClick["Guard: can this click be checked at all?"]
        getClickedInventory{"Does `getClickedInventory()` throw an exception?<br/><i>happens with some custom inventories</i>"}
        getClickedInventory -- "false" --> isPlayerAndInvNotNull{"Is the clicker a `Player` and the clicked inventory not null?<br/><i>null when clicking outside the inventory window</i>"}
    end

    isPlayerAndInvNotNull -- "true" --> buildClickedItem

    subgraph buildClickedItem["Find the ItemStack being moved"]
        isNumberKey{"Is the click type `NUMBER_KEY`?<br/><i>hovering a slot and pressing 1-9 swaps it with that hotbar slot</i>"}
        isNumberKey -- "true" --> getHotbarItem["Get the ItemStack from the pressed hotbar slot<br/><i>note: this is the hotbar item, not the item that moves into the hotbar</i>"] --> createExecutableItemObject
        isNumberKey -- "false" --> getCurrentItem["Get the clicked ItemStack with `getCurrentItem()`"] --> createExecutableItemObject

        createExecutableItemObject["Create a new ExecutableItemObject using the ItemStack"]
        --> isEIValid{"Is the ExecutableItemObject valid?<br/><i>i.e. is it really an EI</i>"}
    end

    isEIValid -- "true" --> directionCheck

    subgraph directionCheck["Is the item coming from outside the player's inventory?"]
        isNotPlayerInventory{"Is the clicked inventory type not `PLAYER`?<br/><i>e.g. a chest, furnace or hopper, so the item is usually moving into the player's inventory</i>"}
    end

    isNotPlayerInventory -- "true" --> pickupLimitCheck

    subgraph pickupLimitCheck["Pickup limit check: stop the player from holding too many EIs"]
        getPickupLimit["Set `cpt` to `0` and get the `pickupLimit` value from the ExecutableItems general config (Default: 100k)<br/><i>`cpt` = how many EIs the player already has</i>"]
        --> isLimitNegativeOne{"Is `limit` `-1`?<br/><i>`-1` turns the limit off</i>"}

        isLimitNegativeOne -- "false" --> iterationThroughInventory

        subgraph iterationThroughInventory["ItemStack for loop through `p.getInventory().getContents()`"]
            nullAndValidCheck{"Is the iterated `ItemStack` not null and a valid `ExecutableItemObject`?"} -- "true" --> addToCPT["Add the iterated `ItemStack`'s amount to `cpt`<br/><i>e.g. a slot with 16 EIs adds 16</i>"]
        end

        iterationThroughInventory --> isItemNull{"Is the clicked ItemStack null?"}
        isItemNull -- "false" --> isOverLimit{"Is `cpt` + the clicked ItemStack's amount `> limit`?<br/><i>e.g. limit 64, 60 EIs held, moving 8: 68 > 64</i>"}
    end

    isOverLimit -- "true" --> blockTransfer

    subgraph blockTransfer["Block the transfer"]
        cancelAndMessage["Cancel the event and send the `PICKUP_LIMIT_MESSAGE` to the player with `%limit%` replaced<br/><i>the item stays where it was</i>"]
    end

    getClickedInventory -- "true" --> returnEarly(["Finish the method"])
    isPlayerAndInvNotNull -- "false" --> returnEarly
    isEIValid -- "false" --> returnEarly
    isItemNull -- "true" --> returnEarly

    isNotPlayerInventory -- "false" --> endOfGraph(["End of Graph<br/><i>the click goes through normally</i>"])
    isLimitNegativeOne -- "true" --> setLimitDefault["Set `limit` to `100000`<br/><i>no check is done</i>"] --> endOfGraph
    isOverLimit -- "false" --> endOfGraph
    cancelAndMessage --> endOfGraph

    classDef startNode fill:#16a34a,stroke:#14532d,stroke-width:3px,color:#ffffff,font-weight:bold;
    class startOfGraph startNode;
    classDef endNode fill:#dc2626,stroke:#7f1d1d,stroke-width:3px,color:#ffffff,font-weight:bold;
    class returnEarly,endOfGraph endNode;

    style guardClick fill:#ef444420,stroke:#ef4444,stroke-width:2px
    style buildClickedItem fill:#06b6d420,stroke:#06b6d4,stroke-width:2px
    style directionCheck fill:#64748b20,stroke:#64748b,stroke-width:2px
    style pickupLimitCheck fill:#f59e0b20,stroke:#f59e0b,stroke-width:2px
    style iterationThroughInventory fill:#f59e0b20,stroke:#d97706,stroke-width:1px,stroke-dasharray:4 3
    style blockTransfer fill:#8b5cf620,stroke:#8b5cf6,stroke-width:2px
```

</div>