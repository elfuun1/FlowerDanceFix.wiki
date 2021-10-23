## Animation Lags
When Flower Dance Fix is configured to have large dance lines, the main event animation may lag, resulting in the dancers dancing out of sync. This is an unfortunate issue with how event commands are processed. Smaller dance lines (9 pairs or less) will keep all the dancers in sync.

## Empty Spots In Dance Lines- Why Isn't an NPC Showing Up?
Due to some quirks in how the flower dance event is set up, and how the game selects sprites for the dance, occasionally dancers selected to participate in the dance may appear invisible during the event.

### Entirely Absent NPCs
During the initial dance event set-up, all NPCs that are to be visible are placed in the scene as spectators. These NPCs then undergo a selection process- any NPC selected to dance will be warped into their dance position by FDF's code. However, if an NPC is initially not present during the event set-up, there is no NPC _to_ be warped, even though the game will still parse the event commands without error. Because of this, there will be a blank space in the dance line. This bug will be fixed in the upcoming FDF version 1.3.

#### Known Mods with Absent NPCs
* Romancable Razmodius [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/3073) by WerewolfMaster (Wizard)
  * Diverse Stardew Valley for Romancable Razmodius [[ModDrop]](https://www.moddrop.com/stardew-valley/mods/580603-diverse-stardew-valley-dsv-seasonal) by the DSV Team (Retexture- Wizard)

### Improper or Missing Sprites
An NPC's spritesheet also may be either missing flower dance sprites, or have sprites that are located at the wrong place in the spritesheet (female dancers will use frames 40-47, and male dancers will use frames 44-47). This may occur with older custom NPCs that were created before the game update that allowed them to dance in the Flower Dance. It also may occur due to spriter error in the mod itself, or in any reskin/retexture mods. This is by no means a game-breaking bug- the game will work perfectly fine! This is a minor graphical bug that in no way impacts the stability of FDF or any custom NPC or custom spritesheet.

As I discover NPCs or spritesheet with incorrect Flower Dance sprites, I'll add them to a list here, and then reach out to the individual mod authors to let them know about the bug, and how to fix it. This list will be updated as quickly as possible after the mod is updated!

#### Known Mods with Incorrect or Missing Sprites
* Kim [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/6486) by ExnoticE (Kim)
* Cotton The Sweetest Shopkeeper [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/8097) by AcidHeartmus (Cotton)
* Denver [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/4594) by balverines (Denver (male), Denver (female))
* Cecilia [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/6246) by balverines (Cecilia)
* Blanche [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/6469) by MIDI (Blanche)
* Wilford [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/7313) by FloranceBless (Wilford)
* Delores [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/5510) by blaaze6 (Delores)
* Soli [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/8254) by Mr_Bob (Soli)
* Sorren [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/4040) by annachibi (Sorren)
* Jade [[ModDrop]](https://www.moddrop.com/stardew-valley/mods/772846-jade-npc) [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/5559) by Malic (Jade)
* Seasonal Villager Outfits ~~[Download Not Available]~~ by Various Contributors () **PARTIALLY WORKING**


### Passing Mods
* Isla [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/6931) by PaperNautilus (Isla)
* Juliet & Jessie [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/6398) by Lemurkat (Juliet, Jessie)
* Jasper [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/5599) by Lemurkat (Jasper)
* East Scarpe [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/5787) by Lemurkat (Aideen)
* Nagito [[ModDrop]](https://www.moddrop.com/stardew-valley/mods/805290-nagito-custom-npc) by Lavender (Nagito)
* Stardew Valley Expanded [[ModDrop]](https://www.moddrop.com/stardew-valley/mods/833179-stardew-valley-expanded) [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/3753) by FlashShifter (Oliva, Victor, Claire, Sophia)
* Ridgeside Village [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/7286) by Rafseazz and the RSV Council (Alissa, Corine, Flor, Maddie, Ysabelle, Ian, Jeric, Kenneth, Phillip, Shiro)
* Lunna - Astray in Stardew Valley [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/6626) by Rafseazz (Lunna, Raphael, Bianka)
* Aspen [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/6754) by Invatorzen (Aspen)
* Chelsea [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/8643) by Eshadow37 (Chelsea)
* Lucikiel [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/6307) by Arknir (Lucikiel)
* College Boy Mike [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/6288) by SYS (Mike)
* Boarding House and Bus Stop Expansion [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/4120) by TrentXV (Sheila, Gregory)
* Nikolai [[ModDrop]](https://www.moddrop.com/stardew-valley/mods/835073-custom-npc-nikolai) [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/4882) by Fellowclown (Nikolai)
* Lyell [[ModDrop]](https://www.moddrop.com/stardew-valley/mods/756287-custom-npc-lyell) [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/4499) by Fellowclown (Lyell)
* John [[ModDrop]](https://www.moddrop.com/stardew-valley/mods/835072-custom-npc-john) [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/4500) by Fellowclown (John)
* Toshinori [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/6617) by AeolianMode (Toshinori)
* Zoro [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/6316) by EmpressKimi (Zoro)
* Shiko [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/3732) by Papaya (Shiko)
* Riley [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/5811) by EssGee (Riley)
* OpenFire [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/7078) by firecherno (OpenFire)
* Abandoned Bride [[Nexus]](https://www.nexusmods.com/stardewvalley/mods/6471) by SYS (Abandoned Bride)
* Diverse Stardew Valley [[ModDrop]](https://www.moddrop.com/stardew-valley/mods/580603-diverse-stardew-valley-dsv-seasonal) by the DSV Team (Retexture- Vanilla Characters)
* Seasonal Villager Outfits ~~[Download Not Available]~~ by Various Contributors (Sam, Harvey, Elliott) **PARTIALLY WORKING**