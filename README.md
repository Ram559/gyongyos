# Heistfall

Robbers and cops in Pearlmont, an invented town: a third-person open-world game played in matches of Bag & Run, with 60 shops and 14 banks to rob, cars and buses to take, and somewhere in town the Gauntlet of Power. Money is in dollars.

Heistfall was called GYTA until version 0.14. The game is in English.

![Main Square](fo_ter.jpg)

## Install

1. Download **[HeistfallSetup.exe](https://github.com/Ram559/gyongyos/releases/latest/download/HeistfallSetup.exe)** and run it.
2. Windows may warn you, because the program is not digitally signed. Then: *More info* → *Run anyway*.
3. Press **Install**. No administrator rights are needed.

After that the **Heistfall** icon on the desktop starts the game. The launcher looks for a new version every time, and downloads only the parts that have changed.

**You need:** 64-bit Windows 10 or 11 and a DirectX 12 graphics card. Ray tracing needs a card that supports it; it can be turned off. Picture quality and sharpness are set on the *Settings* page of the main menu.

## Bag & Run

A match of robbers and cops for up to 32 players, 20 minutes by default. It is the game: you get into the town through a server, and one player is enough to start.

- **The start:** a robber jumps out of a plane above the town, wherever they like, and comes down by parachute. A cop starts at the Police Station, where five police cars wait (F: get in, H: siren); they are locked to robbers. After being knocked out, a robber jumps again from a helicopter and a cop goes back to the station.
- **Robber:** you open crates, rob shops and banks, then call a helicopter at one of the places marked green on the map. Only what you get out is yours: the money, and also the weapons, armor, ammunition and first aid kits you found.
- **Cop:** circles on the map show where the three richest robbers were a few seconds ago. Whoever you cuff, their money is yours.
- **Everything is at stake:** what you take with you, you can lose. If you are killed or cuffed, or walk away from a match, it is gone, whether you found it or bought it. What you carried lies in a bag where you fell, and anybody may pick it up. What stayed in your stash is safe.
- **Inventory:** on this page of the main menu you put together what you take along: two weapons, one armor, ammunition, first aid kits and clothes. You always get a pistol, so an empty stash is never the end. You can repack between two jumps, too.
- **Shop:** the money you got out buys weapons, armor, ammunition, first aid kits and clothes. What you don't need you can sell for a part of its price.

With fewer than five cop players, computer-controlled cops join a robbery, so that there are five against one robber. In a bank they don't wait outside: they come in.

Your money and your stash are kept on your own computer. If the connection to the server breaks, you get back what you took with you.

## Servers

Matches run on servers: a server is the game without a picture, and nobody plays on that computer. Everybody else joins it from the *Play* page of the main menu.

**Joining:** *Play* → choose a server from the list → *Join*. If yours is not on the list, type its address, and the password if it has one; *Add to List* keeps it. Servers on your own network show up by themselves. Everybody has to run the same version.

**Running one:**

1. Start `HeistfallServer.bat` in the folder of the game. A black window shows who comes and goes; Ctrl+C stops the server.
2. Its name, password, number of players and length of a match are in `%LOCALAPPDATA%\HeistfallServer\Saved\Server\server.txt`, made at the first start.
3. For players from the internet, forward **UDP port 7777** in the router to that computer, and allow the game if the Windows firewall asks. Then give them your internet address.

The match begins by itself when the players are ready. The more players there are, the more the computer and the upload speed of the server have to do.

## Controls

| Key | What it does |
|---|---|
| W A S D, mouse | move, look, drive |
| Shift, Space, C | run, jump (handbrake in a car), crouch |
| F | get in and out, steal a car, bus (hold: as a passenger) |
| G | move from the passenger seat to the wheel, steal a bus |
| H | horn, siren in a police car; on foot hold it to use a first aid kit |
| 1–4 or mouse wheel, left and right button, R | change weapon, shoot, aim, reload |
| 5 | the Gauntlet of Power, once you have it: left button beam, right button shockwave (hold it to charge: it reaches farther), Space big jump |
| E | buy, take; crate, helicopter, cuffs |
| Space | as a robber: jump from the plane, open the parachute |
| M, Tab, Esc | map, players, menu |

## Credits

- Map data: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL)
- The data files made from it for the game: the [terkepadatok](terkepadatok) folder, also under the ODbL, free to use
- The town plan of Pearlmont was made from open map data
- Additional building footprints: Overture Maps Foundation, Microsoft ML Buildings (ODbL)
- Photographs used as models for drawing the buildings: the photographers of [Wikimedia Commons](https://commons.wikimedia.org/wiki/Category:Gy%C3%B6ngy%C3%B6s) (CC BY-SA and public domain)
- Terrain: Copernicus DEM GLO-30 © DLR e.V. 2010–2014 and © Airbus Defence and Space GmbH 2014–2018, provided under COPERNICUS by the European Union and ESA; all rights reserved
- Unreal Engine, and elements of City Sample, Lyra and Niagara Examples: Epic Games
- Aeroplane: [AN-2 Military](https://www.fab.com/listings/e1e1129f-9ca2-49f9-b43d-d09d68950659), David-SDUK, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), repainted and modified
- Pistol: [Compact 9mm Service Pistol](https://www.fab.com/listings/3f71c1d9-56c3-45f8-b3cf-82494512f573), ablaradi, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), modified
- Helicopter: MH-6 Little Bird Helicopter Animated, Hephaestus Studio (Fab), repainted
- Assault rifle: FPS Weapon Bundle, Deadghost Interactive (Fab)
- Gunshots: mixed from the recordings of Lyra (Epic Games) and Modern Pistols SFX (Sound Kajiya, Fab)
- Trees: European Hornbeam, and surfaces, plants and posters: Quixel Megascans (Epic Games)
- Movement: Game Animation Sample (Epic Games); FREE Dramatic Death by Darkania Works, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), modified; free packs of RamsterZ, VanillaLoop, voxel vision, Reallusion, MoCap Online, MoCap Central and others; some moves were made from recordings of [mocap.cs.cmu.edu](http://mocap.cs.cmu.edu) (created with funding from NSF EIA-0196217)
- Sounds under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), modified: Free City & Nature Sounds, Free Crowd Cheering Sounds and Free Thunder Sounds by Gregor Quendel; Footsteps Mini Sound Pack by Mechanics Mechanics
- Models under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), modified: Free Realistic CCTV Security Camera System by Bogdan Pirvulescu; Battle Royale Props by ART EQUILIBRIUM; Simple Water Puddles by JVAD3D Models
- Every maker of the sounds, movements, models and effects is named in the game: main menu, *Credits & Licenses*
- Voices: machine voices made with the MOSS-TTS model
- Music, from Pixabay under the [Pixabay Content License](https://pixabay.com/service/license-summary/), all edited: "Ambient Landscape" by Sub_Clair, "Suspense" by leberch, "Epic Action Cinematic Trailer (Epic Emotional)" by BombinSound, "Breach | Tactical Cinematic Action" by diogodasilvasimoes, "Epic Drum And Bass Breakbeat" by AudioDollar, "Action Chase - Adrenaline Soundtrack" by Lilliben, "Countdown" by Kaden_Cook, "Monumental Victory" by BlenderTimer and "failed" by mini_Moss
- Letters: Barlow and Barlow Condensed, © 2017 The Barlow Project Authors (SIL Open Font License 1.1)

Heistfall uses Unreal® Engine. Unreal® is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere. Unreal® Engine, Copyright 1998–2026, Epic Games, Inc. All rights reserved.

The names of the shops, banks, petrol stations and companies in the game are invented, institutions carry general signs; the public statues and fountains are our own designs. The characters are fiction and have nothing to do with any real person or company.

Heistfall is an independent, non-commercial game, not connected with the publishers of other games.
