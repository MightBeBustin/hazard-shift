# Hazard Shift

This Game Off source snapshot contains 108 Unreal assets, including gameplay, UI, weapon, and environment Blueprints and the four arena maps. It includes the release candidate's Augments inventory and wave timing changes. Some referenced assets must be restored separately, and a clean checkout with all dependencies has yet to be tested.

## Dependency restoration

The draft references the sample project’s `Blueprints`, `Input`, and `Levels` folders. It also references Chaotic Skies II, Combat Master Bundle, Customized Soldier, Cyber Living Kitchen, Chronos cyber-metal music, Cyberpunk Industries, Dekogon Drone, Industrial Cargo Ship, the MZST content, Sierra Division Industrial Infrastructure, Soldier 03, and the IMPACT animated weapons bundle. Install licensed packs at their original package paths. This list comes from direct references in the staged files, so a fresh checkout still needs transitive dependency verification.

Hazard Shift is a third-person survival arena shooter set inside a corporate combat broadcast. Play as Veteran, survive timed waves, and spend Scrip on augments between rounds. Earn Fame during combat for stat upgrades.

## Game Off 2026 · SHIFT

A **Shift Change** turns every fifth wave into a swarm round. The run moves from Relay Station through Urban Court and Dockside to Neon Bazaar. Surviving enemies can carry into the next Shift, and the reinforcement mix changes as the wave progresses. Wave 20 is the finale in Neon Bazaar.

## Play on Windows

When the [itch.io page](https://bustingamin.itch.io/hazard-shift) goes live, download the Windows build and extract the entire archive to one folder. Open `CyberpunkArenaGAS.exe` and choose **New Run**.

| Input | Action |
| --- | --- |
| WASD | Move |
| Mouse | Look and aim |
| Left mouse button | Fire |
| Right mouse button | Piercing burst |
| Left Shift | Slide |
| R | Grenade roll |
| Q | Activate equipment when available |
| Esc | Pause during combat |

## Open the Unreal project

1. Install **Unreal Engine 5.8** and open `CyberpunkArenaGAS.uproject`.
2. Install the project dependencies listed below. Restore any separately licensed assets to their original Unreal package paths before opening maps that use them.
3. Open `/Game/CyberpunkArena/Maps/L_CA_MainMenu` to test the menu, or open an arena to work on it directly.
4. To package for Windows, cook the main menu and all four arena maps below. The project’s default game map is the main menu.

| Level | Unreal map |
| --- | --- |
| Main menu | `/Game/CyberpunkArena/Maps/L_CA_MainMenu` |
| Relay Station | `/Game/CyberpunkArena/Maps/L_CA_RelayStation01` |
| Urban Court | `/Game/CyberpunkArena/Maps/L_CA_UrbanCourt01` |
| Dockside | `/Game/CyberpunkArena/Maps/L_CA_Dockside01` |
| Neon Bazaar | `/Game/CyberpunkArena/Maps/L_CA_NeonBazaar01` |

The current project enables GAS Companion and Blueprint Attributes. It also draws on Unreal’s Game Animation Sample and uses the animation and movement plugins listed in the project file, including Pose Search, Motion Warping, Chooser, and Mover. Confirm the final checkout dependency list against the version of the project that is published.

## Credits and third-party assets

Hazard Shift by **MightBe Game Studios**.

The Unreal project uses third-party character, animation, environment, UI, audio, and music assets. See the [dependency inventory](Game-Off-2026-asset-review.md) for the current pack and path review. Obtain separately licensed assets from their publishers. Those assets remain subject to their original licenses.

## AI assistance

AI tools assisted with planning, Unreal Blueprint implementation, environment dressing, troubleshooting, testing, and documentation. The developer directed the design and reviewed the work.

## Files omitted from this snapshot

The following files require further redistribution review. The main menu map is among them. A complete project checkout needs these files as well as the dependencies above.

- `Content/CyberpunkArena/Enemies/BP_CA_Grunt.uasset`
- `Content/CyberpunkArena/Enemies/BP_CA_Katana.uasset`
- `Content/CyberpunkArena/Maps/Dockside/BP_CA_DockBreakwater.uasset`
- `Content/CyberpunkArena/Maps/Dockside/BP_CA_DockQuayDressing.uasset`
- `Content/CyberpunkArena/Maps/Dockside/BP_CA_DocksideHorizontalWallBands.uasset`
- `Content/CyberpunkArena/Maps/Dockside/BP_CA_DocksideSky02Preview.uasset`
- `Content/CyberpunkArena/Maps/L_CA_MainMenu.umap`
- `Content/CyberpunkArena/Maps/NeonBazaar/BP_CA_BazaarBuiltInServices.uasset`
