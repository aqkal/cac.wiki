Sprint 3 – Player Persistence, Room Spawns, and Transitions

Overview
- Goal: Make the player persistent across rooms so that inventory, stamina, and health remain the same everywhere, and ensure the death screen appears after the player dies.
- Outcomes:
  - Player entity is preserved between areas; the same instance (and its components) moves to the next room. That means inventory contents, stamina level, and health value all carry over automatically.
  - Each area respects doorway‑dependent spawns via a mutable `PLAYER_SPAWN` set just before transition.
  - New game/restart still begins with a fresh player (so persistence only applies during the session).
  - Death screen is shown when the player dies (checked every frame in the main game screen).
  - Removed legacy stamina/health caching (no longer needed since the entity itself is preserved).
  - Added unit tests for spawns and player reuse.

Key Concepts
1) Player Persistence
- During area transitions, the player entity (and its components) is preserved and re-used. Because we keep the same instance, the player’s inventory, stamina, and health persist across all rooms.
- On new game start/restart, global services are cleared so a fresh player is created (persistence applies within a session, not across restarts).

2) Entry-Specific Spawns
- Each area owns a static, mutable `PLAYER_SPAWN` (`GridPoint2`).
- Before transitioning to the next area, set that area’s `PLAYER_SPAWN` via `TargetArea.setRoomSpawn(new GridPoint2(x, y))`, then call `clearAndLoad(...)`.
- The next area’s `spawnPlayer()` must be:
  - `return spawnOrRepositionPlayer(PLAYER_SPAWN);`

What Changed (Code-Level)
1) GameArea transitions
- Player is preserved across transitions by `clearAndLoad(...)`. This guarantees inventory/stamina/health persist naturally.
- Partner/companion NPCs with `CompanionFollowShootComponent` are also preserved.

2) Standardized player spawn
- All areas changed to:
  - `private static GridPoint2 PLAYER_SPAWN = new GridPoint2(a, b);` (mutable)
  - `private Entity spawnPlayer() { return spawnOrRepositionPlayer(PLAYER_SPAWN); }`
  - `public static void setRoomSpawn(GridPoint2 newSpawn) { ClassName.PLAYER_SPAWN = newSpawn; }`

3) Service lifecycle
- New game: `MainGameScreen` constructor calls `ServiceLocator.clear()` to ensure a fresh session and new player.
- Menus/screens: do not clear during normal area transitions.
- Removed stamina/health caching mechanism (not required since the entity is preserved).

4) Death screen logic
- In `MainGameScreen.render(...)`, the game polls the player’s `CombatStatsComponent`. When `isDead()` returns true, `setDeathScreen()` is called to transition to the death screen.

Files Updated (high-level)
- Areas: `ForestGameArea`, `Reception`, `MainHall`, `OfficeGameArea`, `ResearchGameArea`, `SecurityGameArea`, `ShippingGameArea`, `ServerGameArea`, `TunnelGameArea`, `MovingBossRoom`, `FlyingBossRoom`, `StaticBossRoom`, `StorageGameArea`.
  - `PLAYER_SPAWN` made mutable; `setRoomSpawn` assigns to `PLAYER_SPAWN`; `spawnPlayer` uses `spawnOrRepositionPlayer(PLAYER_SPAWN)`.
- `ElevatorGameArea`: adjusted entry into Office to avoid an immediate re-trigger loop (spawn `(24, 22)`).
- `GameArea`
  - Transition helper preserves player and partner NPCs.
- `ServiceLocator`
  - Removed stamina/health caching variables and methods.
  - `clear()` used for new game resets.
- `PlayerFactory`
  - Removed stamina/health restoration from caching.
  - Player creation unchanged functionally.

Entry Spawn Examples
- Example: Elevator → Office uses `(24, 22)` to avoid spawning on the doorway trigger.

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
4) Before initiating the transition (e.g., from an interaction/trigger in the current room)
```
TargetArea.setRoomSpawn(new GridPoint2(nx, ny));
clearAndLoad(() -> new TargetArea(terrainFactory, cameraComponent));
```

Testing
- Unit tests added under `source/core/src/test/com/csse3200/game/areas/`:
  - `PlayerSpawnConfigTest`: verifies each area’s `setRoomSpawn` updates `PLAYER_SPAWN` and that it is not `final`.
  - `SpawnOrRepositionPlayerTest`: verifies first call creates player, subsequent calls reuse and reposition it (validating persistence of a single player instance across areas).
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
- Preserve player across area transitions so inventory, stamina, and health persist across rooms; preserve partner NPCs.
- Standardize area spawns via mutable `PLAYER_SPAWN` and `setRoomSpawn`.
- Remove legacy stamina/health caching from `ServiceLocator`, `PlayerFactory`, and `StaminaComponent`.
- Add unit tests for spawn config and player reuse.
- Adjust Elevator → Office spawn to avoid door loop.
- Confirm death screen triggers when `CombatStatsComponent.isDead()` is true.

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
  participant Discovery as DiscoveryService
  
  Player->>Door: Collide
  Door->>CurrentArea: onEntered() (postRunnable)
  
  CurrentArea->>CurrentArea: TargetArea.setRoomSpawn(...)
  CurrentArea->>CurrentArea: clearAndLoad(() -> new TargetArea(...))
  
  CurrentArea->>CurrentArea: beginTransition()
  CurrentArea->>Service: setTransitioning(true)
  Service-->>CurrentArea: return
  
  Note over CurrentArea: Phase 1: Disable non-player entities
  loop Disable non-player entities
    CurrentArea->>CurrentArea: setEnabled(false) for non-player entities
  end
  
  Note over CurrentArea: Phase 2: Dispose and preserve (postRunnable)
  CurrentArea->>CurrentArea: dispose all except player and partner(s)
  CurrentArea->>CurrentArea: re-add preserved player to area entity list
  
  Note over CurrentArea: Phase 3: Build next area (postRunnable)
  CurrentArea->>NextArea: nextAreaSupplier.get()
  NextArea-->>CurrentArea: return
  CurrentArea->>Service: registerGameArea(NextArea)
  Service-->>CurrentArea: return
  CurrentArea->>NextArea: create()
  NextArea-->>CurrentArea: return
  
  NextArea->>NextArea: spawnPlayer() → spawnOrRepositionPlayer(PLAYER_SPAWN)
  NextArea-->>NextArea: return
  
  NextArea->>Discovery: discover(areaName)
  Discovery-->>NextArea: return
  
  NextArea->>CurrentArea: endTransition()
  CurrentArea->>Service: setTransitioning(false)
  Service-->>CurrentArea: return
```

## Class Relationships (clean view)

```mermaid
classDiagram
  direction LR

  class ServiceLocator {
    <<static>>
    +registerEntityService(service)
    +registerGameArea(area)
    +registerPlayer(player)
    +getPlayer() Entity
    +getEntityService() EntityService
    +isTransitioning() bool
    +setTransitioning(bool)
    +clear()
    +clearExceptPlayer()
  }

  class GameArea {
    +create()
    +spawnOrRepositionPlayer(spawn: GridPoint2) Entity
    +clearAndLoad(next: Supplier~GameArea~)
    +spawnEntity(entity: Entity)
    +spawnEntityAt(entity, pos, centered, register)
    +beginTransition() bool
    +endTransition()
    +isPartnerNPC(entity: Entity) bool
    -areaEntities: List~Entity~
  }

  class EntityService {
    +register(entity: Entity)
    +unregister(entity: Entity)
    +update()
    +dispose()
    +disposeExceptPlayer()
    +getEntities() Array~Entity~
  }

  class DoorComponent {
    -onEntered: Runnable
    +onEntered()
  }

  class PlayerFactory {
    +createPlayer() Entity
  }

  class Entity {
    +addComponent(component)
    +getComponent(type)
    +dispose()
    +setPosition(pos: Vector2)
    +setEnabled(enabled: bool)
    +create()
    +update()
    +earlyUpdate()
  }

  class DiscoveryService {
    +discover(areaName: String)
  }

  %% Relationships
  ServiceLocator "1" <.. "0..*" GameArea : resolves services
  ServiceLocator "1" --> "1" EntityService : manages
  ServiceLocator "1" --> "0..1" Entity : stores player
  ServiceLocator "1" --> "1" DiscoveryService : manages
  GameArea "1" --> "0..*" Entity : spawns / manages
  GameArea "1" <.. "1" EntityService : uses for registration
  GameArea "1" <.. "1" DiscoveryService : uses for discovery
  DoorComponent "1" ..> "1" GameArea : triggers clearAndLoad()
  PlayerFactory "1" --> "0..1" Entity : builds
  EntityService "1" --> "0..*" Entity : manages lifecycle
```