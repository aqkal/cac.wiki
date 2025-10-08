Player Persistence and Area Transition System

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

Files Updated 
- Areas: `ForestGameArea`, `Reception`, `MainHall`, `OfficeGameArea`, `ResearchGameArea`, `SecurityGameArea`, `ShippingGameArea`, `ServerGameArea`, `TunnelGameArea`, `MovingBossRoom`, `FlyingBossRoom`, `StaticBossRoom`, `StorageGameArea`.
  - `PLAYER_SPAWN` made mutable; `setRoomSpawn` assigns to `PLAYER_SPAWN`; `spawnPlayer` uses `spawnOrRepositionPlayer(PLAYER_SPAWN)`.
- `GameArea`
  - Transition helper preserves player and partner NPCs.
- `ServiceLocator`
  - Removed stamina/health caching variables and methods.
  - `clear()` used for new game resets.
- `PlayerFactory`
  - Removed stamina/health restoration from caching.
  - Player creation unchanged functionally.


Testing
- Unit tests added under `source/core/src/test/com/csse3200/game/areas/`:
  - `PlayerSpawnConfigTest`: verifies each area’s `setRoomSpawn` updates `PLAYER_SPAWN` and that it is not `final`.
  - `SpawnOrRepositionPlayerTest`: verifies first call creates player, subsequent calls reuse and reposition it (validating persistence of a single player instance across areas).
- Run: `./gradlew :source:core:test`

Troubleshooting
- Spawns always the same:
  - Ensure `PLAYER_SPAWN` is mutable.
  - Ensure `setRoomSpawn` assigns to `ClassName.PLAYER_SPAWN` (not to a different field).
  - Ensure `spawnPlayer()` returns `spawnOrRepositionPlayer(PLAYER_SPAWN)`.


Links
- Tests: `source/core/src/test/com/csse3200/game/areas/`
- Example areas: `source/core/src/main/com/csse3200/game/areas/`

Diagrams (Mermaid)

Sequence: Area Transition Preserving Player

```mermaid
sequenceDiagram
  autonumber
  participant Player
  participant Door as Door Component
  participant Area as Current Area
  participant SL as ServiceLocator
  participant Next as Next Area

  Player->>Door: touch / interact
  Door-->>Area: onEntered()
  Area-->>Door: return

  Note over Area: Choose entry tile for Next Area
  Area->>Area: TargetArea.setRoomSpawn(spawn)
  Area-->>Area: return

  Area->>SL: beginTransition()
  SL-->>Area: return
  SL->>SL: setTransitioning(true)
  Area->>Area: clearAndLoad(() -> new TargetArea(...))

  Area->>Area: keep Player (and partner)
  Area-->>Area: return
  Area->>Area: dispose non-player entities
  Area-->>Area: return

  Note right of Next: Build next area
  Area->>Next: construct TargetArea
  Next-->>Area: return
  Next->>SL: registerGameArea(Next)
  SL-->>Next: return
  Next->>Next: create()
  Next-->>Next: return

  alt player exists
    Next->>Player: setPosition(tileToWorld(PLAYER_SPAWN))
    Player-->>Next: return
    Next->>Next: spawnEntity(Player)
    Next-->>Next: return
  else create player
    Next->>Next: Player = PlayerFactory.createPlayer()
    Next-->>Next: return
    Next->>Next: spawnEntityAt(Player, PLAYER_SPAWN)
    Next-->>Next: return
  end

  Next->>SL: endTransition()
  SL-->>Next: return
  SL->>SL: setTransitioning(false)
```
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