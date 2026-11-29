# Third-party dependencies — review before publishing

This inventory is based on the November 27 Windows candidate’s staging manifest and the current project settings. It is a starting point for the jam build audit. A directory in the cook can include transitive, unused, or explicitly staged assets. Presence in the build does not establish redistribution permission.

| Unreal content root | Dependency or role |
| --- | --- |
| `/Game/Characters`, `/Game/Blueprints`, `/Game/Levels`, `/Game/Audio`, `/Game/Input` | Game Animation Sample foundation and project adaptations. Review these folders file by file so our changes stay in the export. |
| `/Game/MetaHumans` | MetaHuman content pulled into the previous build. Identify the referenced assets and their applicable terms. |
| `/Game/MZST` | Combat and environment assets used by project Blueprints. Verify pack title and publisher. |
| `/Game/Customized_Soldier`, `/Game/Soldier_03` | Character meshes and materials for the combat roster. |
| `/Game/Weapon_IMPACT_Animated_Gun_Bundle` | Weapon assets, including the presentation dependencies of the current rifle setup. |
| `/Game/DekogonDrone01` | Dekogon drone presentation. |
| `/Game/SD_Art/Industrial_Infrastructure` | Industrial Infrastructure by Sierra Division, used for walls, structural meshes, and floor materials. |
| `/Game/CyberpunkIndustries` | Cyberpunk Industries Vol. 1 by Softkick Game Studio. The local catalog marks the entitlement CC BY. Verify the exact version and required credit before publishing. |
| `/Game/Cyber_Living_Kitchen` | Props used in arena dressing. |
| `/Game/Cyber_Metal_Music_Chronos` | Music content present in the previous build. Verify the music’s distribution and attribution terms. |

Also check retargeted animation derivatives, the gameplay and editor plugins in `CyberpunkArenaGAS.uproject`, and any newly referenced content in the final cook. Retargeted copies can still carry the original asset’s license restrictions. Document missing dependencies, exact paths, and legitimate installation steps in the public export.

Treat cooked-game distribution and public-source redistribution as separate checks. Publish the project’s own shareable source and configuration, and document separately licensed dependencies. Record provenance and attribution with the final export.

