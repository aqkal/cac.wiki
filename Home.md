Sprint 3 – Player Persistence, Room Spawns, and Transitions

Overview
- Goal: Keep the player entity alive across room transitions, and spawn at doorway-specific tiles based on where the player entered from.
- Outcomes:
  - Player is preserved between areas; recreated cleanly only on new game.
  - Each area now respects doorway-dependent spawn points via a mutable `PLAYER_SPAWN` that is set just before transition.
  - Removed unused stamina/health caching to simplify lifecycle.
  - Added unit tests for spawns and player reuse.

Key Concepts
1) Player Persistence
- During area transitions, the player entity is preserved and re-used.
- On new game start/restart, global services are cleared so a fresh player is created.

2) Doorway-Dependent Spawns
- Each area owns a static, mutable `PLAYER_SPAWN` (`GridPoint2`).
- Door handlers in the current area set the target area’s `PLAYER_SPAWN` via `TargetArea.setRoomSpawn(new GridPoint2(x, y))` before calling `clearAndLoad(...)`.
- The next area’s `spawnPlayer()` must be:
  - `return spawnOrRepositionPlayer(PLAYER_SPAWN);`

What Changed (Code-Level)
1) GameArea transitions
- Player is preserved across transitions by `clearAndLoad(...)`.
- Partner/companion NPCs with `CompanionFollowShootComponent` are also preserved.

2) Standardized player spawn
- All areas changed to:
  - `private static GridPoint2 PLAYER_SPAWN = new GridPoint2(a, b);` (mutable)
  - `private Entity spawnPlayer() { return spawnOrRepositionPlayer(PLAYER_SPAWN); }`
  - `public static void setRoomSpawn(GridPoint2 newSpawn) { ClassName.PLAYER_SPAWN = newSpawn; }`

3) Service lifecycle
- New game: `MainGameScreen` constructor calls `ServiceLocator.clear()` to ensure a fresh session and new player.
- Menus/screens: do not clear during normal area transitions.
- Removed stamina/health caching mechanism.

Files Updated (high-level)
- Areas: `ForestGameArea`, `Reception`, `MainHall`, `OfficeGameArea`, `ResearchGameArea`, `SecurityGameArea`, `ShippingGameArea`, `ServerGameArea`, `TunnelGameArea`, `MovingBossRoom`, `FlyingBossRoom`, `StaticBossRoom`, `StorageGameArea`.
  - `PLAYER_SPAWN` made mutable; `setRoomSpawn` assigns to `PLAYER_SPAWN`; `spawnPlayer` uses `spawnOrRepositionPlayer(PLAYER_SPAWN)`.
- `ElevatorGameArea`
  - Left door → Office: adjusted spawn to avoid bouncing back through the door (currently `(24, 22)`).
- `GameArea`
  - Transition helper preserves player and partner NPCs.
- `ServiceLocator`
  - Removed stamina/health caching variables and methods.
  - `clear()` used for new game resets.
- `PlayerFactory`
  - Removed stamina/health restoration from caching.
  - Player creation unchanged functionally.

Doorway Spawn Mapping (examples)
- Reception → MainHall: `(8, 8)`
- MainHall → Security: `(6, 8)`
- Forest → Reception: `(24, 8)`
- Tunnel → Server: `(25, 24)`
- Storage → Shipping: `(26, 20)`
- Elevator → Office: `(24, 22)`
- Elevator → Research: `(6, 8)`

How to Add/Update a Room
1) Define a mutable spawn
```
private static GridPoint2 PLAYER_SPAWN = new GridPoint2(x, y);
```
2) Implement spawnPlayer
```
private Entity spawnPlayer() {
    return spawnOrRepositionPlayer(PLAYER_SPAWN);
}
```
3) Implement setRoomSpawn
```
public static void setRoomSpawn(GridPoint2 newSpawn) {
    if (newSpawn == null) return;
    ClassName.PLAYER_SPAWN = newSpawn;
}
```
4) In the door handler of the current room
```
TargetArea.setRoomSpawn(new GridPoint2(nx, ny));
clearAndLoad(() -> new TargetArea(terrainFactory, cameraComponent));
```

Testing
- Unit tests added under `source/core/src/test/com/csse3200/game/areas/`:
  - `PlayerSpawnConfigTest`: verifies each area’s `setRoomSpawn` updates `PLAYER_SPAWN` and that it is not `final`.
  - `SpawnOrRepositionPlayerTest`: verifies first call creates player, subsequent calls reuse and reposition it.
- Run: `./gradlew :source:core:test`

Troubleshooting
- Spawns always the same:
  - Ensure `PLAYER_SPAWN` is mutable (not `final`).
  - Ensure `setRoomSpawn` assigns to `ClassName.PLAYER_SPAWN` (not to a different field).
  - Ensure `spawnPlayer()` returns `spawnOrRepositionPlayer(PLAYER_SPAWN)`.
- Entering a room immediately bounces you back:
  - Nudge the target spawn 1 tile inward from the door.
  - Or slightly shift the door trigger or wall thickness.
- New game still reuses old player:
  - Ensure `MainGameScreen` calls `ServiceLocator.clear()` in its constructor.

Changelog (Sprint 3)
- Preserve player across area transitions; preserve partner NPCs.
- Standardize area spawns via mutable `PLAYER_SPAWN` and `setRoomSpawn`.
- Remove stamina/health caching from `ServiceLocator`, `PlayerFactory`, and `StaminaComponent`.
- Add unit tests for spawn config and player reuse.
- Adjust Elevator → Office spawn to avoid door loop.

Links
- Tests: `source/core/src/test/com/csse3200/game/areas/`
- Example areas: `source/core/src/main/com/csse3200/game/areas/`

Diagrams (Mermaid)

Sequence: Area Transition Preserving Player

```mermaid
sequenceDiagram
  participant Player
  participant CurrentArea as Current GameArea
  participant Door as DoorComponent
  participant Service as ServiceLocator
  participant NextArea as Next GameArea

  Player->>Door: Collide
  Door-->>CurrentArea: onEntered() (postRunnable)
  CurrentArea->>CurrentArea: TargetArea.setRoomSpawn(...)
  CurrentArea->>CurrentArea: clearAndLoad(() -> new TargetArea(...))
  CurrentArea->>Service: beginTransition() / setTransitioning(true)

  loop Dispose non-player entities
    CurrentArea->>CurrentArea: dispose all except player and partner(s)
  end

  CurrentArea->>Service: re-add preserved player to area entity list
  CurrentArea->>NextArea: build next area on next frame
  NextArea->>NextArea: create()
  NextArea->>NextArea: spawnPlayer() → spawnOrRepositionPlayer(PLAYER_SPAWN)
  NextArea->>Service: endTransition() / setTransitioning(false)
```

Class Relationships (clean view)

```mermaid
classDiagram
  direction LR

  class ServiceLocator {
    <<static>>
    +registerEntityService(service)
    +registerRenderService(service)
    +registerResourceService(service)
    +registerTimeSource(source)
    +registerGameArea(area)
    +registerPlayer(player)
    +getPlayer() Entity
    +isTransitioning() bool
    +setTransitioning(bool)
    +clear()
  }

  class GameArea {
    +create()
    +spawnOrRepositionPlayer(spawn: GridPoint2) Entity
    +clearAndLoad(next: Supplier<GameArea>)
    +spawnEntity(entity: Entity)
  }

  class DoorComponent {
    -onEntered: Runnable
    +create()
  }

  class PlayerFactory {
    +createPlayer() Entity
  }

  class Entity {
    +addComponent(c)
    +dispose()
    +setPosition(x, y)
  }

  %% Relationships
  ServiceLocator <.. GameArea : resolves services
  ServiceLocator <.. PlayerFactory : resource/input access
  GameArea --> Entity : spawns / manages
  GameArea --> ServiceLocator : transitions
  DoorComponent ..> GameArea : triggers clearAndLoad()
  PlayerFactory --> Entity : builds
```
