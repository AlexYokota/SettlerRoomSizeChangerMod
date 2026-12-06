<h1>
  <img src="preview.png" width="72" align="middle" alt="Settler Room Size Changer icon">
  Settler Room Size Changer
</h1>

A Necesse mod that adds fake interior doors which do not split rooms, and a tool to grow or shrink a settler's room by hand, so a settler can benefit from their whole house and garden.<br>
**[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3794296907)** · Java · Gradle

## Overview

In vanilla Necesse a settler's room is the enclosed space around their bed, and a door counts as a wall for that calculation. Giving a settler a proper house with a kitchen, bathroom, living room and study therefore does nothing for them: only the bedroom counts towards their happiness. This mod fixes that from two sides. Fake doors look and work like doors but are invisible to the room calculation, so an interior full of fake doors becomes one big room. A new Adjust room tool lets you add or remove tiles by hand, which also allows outdoor areas such as a garden to count. Everything feeds into the game's own happiness calculation, so room-related settler traits keep working.

![The settler list with the new Adjust room button](preview1.png)

*The settler list, with the new Adjust room button in front of each settler's bed assignment.*

![A fake door in the build menu and a house highlighted as one room](preview2.png)

*Fake doors in the build menu (here a Fake Wood Door) and a house whose interior is highlighted as a single room.*

![A settler's room extended over the surrounding garden](preview3.png)

*The Adjust room tool: the purple overlay shows the tiles of the settler's room, here extended over the garden around the house.*

## Features

- **Fake doors.** A fake twin of every door, crafted like the original. They open, close and look like the original, but do not count as a wall for room calculations
- **Whole-house rooms.** Use a normal door to the outside and fake doors inside, and every connected space counts as the room of the settler who owns a bed in it
- **Adjust room tool.** A button in the settler list (the same menu that assigns beds) shows the tiles of a settler's room as an overlay. Drag with the left mouse button to add an area, hold Shift while dragging to remove one, and right click to leave the tool
- **Gardens count.** Added tiles can be outdoor tiles, so a backyard or an indoor garden can contribute to the room
- **Shared rooms merge.** Dragging over another settler's bed combines the two rooms, and a change to the size of one connected room applies to the others. Removing a bed from the room removes its whole room again
- **Traits keep working.** The mod recalculates the game's own room statistics, so happiness effects and room traits see the merged room
- **Safe editing.** The vanilla part of a room cannot be removed, added areas have to connect to the room, and tiles that cannot be added are flashed in red
- **Saved with the settlement.** Manual room tiles are stored in the settlement's save data
- **Built for multiplayer.** Every change is a request that the server validates

## How it works

The mod has two halves that meet in one patch: the fake doors change what counts as a room, and the room merger changes what the game's room statistics are calculated from. Manual tiles feed into the same merger.

### Fake doors

The room system sorts every solid object by a `RegionType`. A vanilla door has the region type `DOOR`, which counts as a room boundary, while the fence gate type is a door that does not divide a room. `FakeWallDoorObject` extends the vanilla `WallDoorObject` and simply sets its region type to `FENCE_GATE`, so it draws, collides and interacts like a door and the room system treats it as open floor. `FakeWallDoorOpenObject` is the matching open state.

The fake twins are created automatically. The mod patches `WallDoorObject.registerDoorPair` with an `@Advice.OnMethodExit`, so every door pair registered through that method gets a fake pair registered right after it, and the original result is left untouched.

```java
@ModMethodPatch(target = WallDoorObject.class, name = "registerDoorPair", arguments = {String.class, WallObject.class, float.class, boolean.class, boolean.class})
public class WallDoorRegisterPatch {

    @Advice.OnMethodExit
    public static void onExit(@Advice.Argument(0) String stringIDPrefix, @Advice.Argument(1) WallObject wallObject, @Advice.Argument(2) float brokerValue, @Advice.Argument(3) boolean itemObtainable, @Advice.Argument(4) boolean itemCountInStats, @Advice.Return(readOnly = false) int[] result) {
        FakeDoorRegistrar.registerFakeDoorPair(stringIDPrefix, wallObject, brokerValue, itemObtainable, itemCountInStats, result);
    }
}
```

A fake door gets the name "Fake" plus the original name, and its item icon is the original door icon with a badge merged on top. In `postInit`, the recipes of the base game are scanned and every door recipe is copied for its fake twin with the same ingredients and workstation.

### Merging rooms

Vanilla calculates a room's statistics in `SettlementRoom.calculateStats`: which tiles belong to it, which beds, how many of each room property and furniture type, and which happiness object each settler gets. The mod wraps that method. Its `@Advice.OnMethodEnter` remembers whether the stats were already calculated, and its `@Advice.OnMethodExit` runs `RoomStatsMerger.merge` only when the vanilla calculation actually ran.

The merger starts from the beds of the room and walks outwards with a queue:

1. For each bed it collects the tiles of the room around it, where a room is what the region system returns with fake doors as open connections.
2. It adds the tiles the player assigned to that bed by hand.
3. Any other bed found on those tiles, or any bed that claims one of these tiles, joins the group and is processed the same way.

The result is one group of beds and one set of tiles. The merger then recounts room properties, furniture types and happiness objects over the union of tiles with the same rules as the vanilla code, including the outside floor property for tiles that are not floor, and hands the happiness objects out to the group's settlers in bed order. It keeps the vanilla door and window counts, writes the merged data into every room of the group through reflection, and calls the game's own `calculateHappinessModifiers`. Settlers whose room changed are marked dirty, and beds that left the group are recalculated.

### Manual room tiles

`AssignedRoomTilesManager` holds the manually assigned tiles per bed, in both directions (tiles per bed and beds per tile) so the merger can find every bed that claims a tile. It is kept per settlement and saved by two small patches on `SettlementRoomsManager.addSaveData` and `loadSaveData`, which write and read a `FAKEDOORS_ROOM_TILES` block with the bed and tile positions, translated by the same offsets the game applies to its own data.

### The Adjust room tool

A patch on `SettlementSettlersForm.addSettlers` runs after the vanilla settler list is built, finds the bed assignment buttons by position, and adds an Adjust room button next to each. The button is red when the settler has no bed. Clicking it installs `AdjustRoomTilesGameTool`, which draws the room tiles as a purple overlay, shows the drag area while the mouse button is held, and flashes tiles the server refused in red.

The tool never changes anything itself. Four small packets carry the conversation:

- `PacketRequestRoomTilesSnapshot` asks the server for the current tiles of a room
- `PacketAdjustRoomTiles` sends the dragged area, with an add flag, for one bed
- `PacketRoomTilesSnapshot` returns the current tiles
- `PacketRoomTilesRejected` returns tiles that could not be added

The server checks that the player is on the right level, that the bed is inside a settlement the player has access to and that the bed is valid. An added area is filtered so that only tiles connected to the existing room, directly or through other tiles of the same drag, are accepted. A removal on a bed severs its manual connection and removes its tiles from the group, while a removal on a plain tile only removes tiles that were added by hand. The server then recalculates the room and answers with a snapshot. Every request carries a sequence number, and the client ignores answers that are not for its latest request.

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: Adjust request (bed, dragged tiles, add or remove, sequence)
    Note right of Server: Check level, settlement access and bed
    Note right of Server: Keep only tiles connected to the room
    Note right of Server: Update the manual tiles and recalculate the room
    Server-->>Client: Snapshot of the room tiles
    Server-->>Client: Tiles that were rejected, if any
    Note over Client: Answers with an older sequence number are ignored
```

## Installation

Subscribe on the [Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3794296907) and Steam downloads the mod for you. Enable it in Necesse's mod list if it is not already enabled, then load your world. Fake doors are crafted like their normal versions, and the Adjust room button appears in the settler list of your settlement.

**Multiplayer.** The mod has to be installed on the server as well as on the players' clients, because the server validates every change and the room calculation runs there.

**Configuration.** There is nothing to configure.

**Good to know.**
- Use a normal door for the way from the outside to the inside. Fake doors do not close a room, so a space that only has fake doors still counts as outdoors
- Vanilla limits a continuous indoor room to 500 tiles. Manually added areas are not capped by the mod, but very large rooms may behave oddly
- The tiles of the vanilla room cannot be removed, which prevents sharing a room without a penalty

## Building from source

The build compiles against the game's own `Necesse.jar` and `lib` folder, so you need Necesse installed and a JDK. I build with JDK 12, while the code itself is compiled at Java 8 level. The Gradle wrapper is included, so no separate Gradle install is needed.

1. Set `gameDirectory` at the top of `build.gradle` to your Necesse install folder. The build stops with an error if it cannot find `Necesse.jar` there.
2. Point `JAVA_HOME` at your JDK and run the `buildModJar` task from the repository root. In PowerShell:

   ```powershell
   $env:JAVA_HOME = "C:\Program Files\Java\jdk-12.0.2"
   .\gradlew.bat buildModJar
   ```

   The mod jar is written to `build/jar/Fake Doors.jar`.
3. To test the built mod without being subscribed to it on Steam, and to publish or update it, add a launch option to Necesse in Steam that points at the build output:

   ```
   -mod G:\path\to\FakeDoors\build\jar
   ```

   When the game is started with that option, the in-game mod browser lets you upload the mod as a new Workshop item or update the existing one.

## Tech stack

- Java, compiled at source and target level 1.8
- Gradle build (wrapper included) that generates the mod info file and packages the mod jar
- Necesse modding API: wall and door objects, the region and settlement room systems, game tools and HUD elements, network packets, settlement save data and the recipe registry
- ByteBuddy method advice for the game hooks, with reflection into private room fields
- Mod ID `thealmightylootius.fakedoors`