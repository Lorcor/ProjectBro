# Assets

| Name | Autor | Link | Lizenz | Ordner |
|---|---|---|---|---|
| Free CC0 Modular Animated Vector Characters 2D | rgsdev | https://opengameart.org/content/free-cc0-modular-animated-vector-characters-2d | CC0 | assets/sprites, assets/menu (Hauptmenü, gebaut mit tools/menu_art), assets/ground, Symbol assets/icon.png und tools/release/icon.ico |
| Symbole von game-icons.net | siehe unten | https://game-icons.net, https://github.com/game-icons/icons | CC BY 3.0 (einzelne CC0) | assets/icons, Körper vieler Monster in assets/sprites/enemies_*.png und big_*.png |
| Particle Pack | Kenney | https://opengameart.org/content/particle-pack-80-sprites | CC0 | assets/fx |
| Interface Sounds | Kenney | https://opengameart.org/content/interface-sounds | CC0 | assets/audio |
| 50 RPG Sound Effects | Kenney | https://opengameart.org/content/50-rpg-sound-effects | CC0 | assets/audio |
| Heavy Battle Music | Davieplier | https://opengameart.org/content/heavy-battle-music | CC0, Nennung erwünscht | assets/music |
| Synthwave House Loop | Fupi | https://opengameart.org/content/synthwave-house-loop | CC0 | assets/music |
| Urban Shop | MintoDog | https://opengameart.org/content/urban-shop | CC0 | assets/music |
| Midnight Drive | congusbongus | https://opengameart.org/content/midnight-drive | CC0 | assets/music |
| Android Assault | Umplix | https://opengameart.org/content/android-assault | CC0 | assets/music |
| Virtual Rush | vitalezzz | https://opengameart.org/content/virtual-rush | CC0 | assets/music |
| Espelhar - LOUD Melodic EDM | Fupi | https://opengameart.org/content/espelhar-loud-melodic-edm | CC0 | assets/music |
| Technological Menace | Umplix | https://opengameart.org/content/technological-menace | CC0 | assets/music |
| Trance Boss Battle | MintoDog | https://opengameart.org/content/trance-boss-battle | CC0 | assets/music |
| Fast fight / battle music (looped) | Ville Nousiainen (Schleife von XCVG) | https://opengameart.org/content/fast-fight-battle-music-looped | CC0 | assets/music |
| The Final Mega Boss! | Umplix | https://opengameart.org/content/the-final-mega-boss | CC0 | assets/music |
| Trance Battle | MintoDog | https://opengameart.org/content/trance-battle | CC0 | assets/music |
| 75 breaking / falling / hit sfx | rubberduck | https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx | CC0 | assets/audio (Auswahl: tools/build_sounds.py) |
| 100 CC0 SFX #2 | rubberduck | https://opengameart.org/content/100-cc0-sfx-2 | CC0 | assets/audio (Auswahl: tools/build_sounds.py) |
| 80 CC0 RPG SFX | rubberduck | https://opengameart.org/content/80-cc0-rpg-sfx | CC0 | assets/audio (Auswahl: tools/build_sounds.py) |
| 40 water / splash / slime SFX | rubberduck | https://opengameart.org/content/40-cc0-water-splash-slime-sfx | CC0 | assets/audio (Auswahl: tools/build_sounds.py) |
| 50 CC0 Sci-Fi SFX | rubberduck | https://opengameart.org/content/50-cc0-sci-fi-sfx | CC0 | assets/audio (Auswahl: tools/build_sounds.py) |
| 100 metal and wood SFX | rubberduck | https://opengameart.org/content/100-cc0-metal-and-wood-sfx | CC0 | assets/audio (Auswahl: tools/build_sounds.py) |
| Input Prompts 1.5A | Kenney | https://opengameart.org/content/input-prompts, https://kenney.nl/assets/input-prompts | CC0 | assets/prompts |
| Lilita One | Juan Montoreano | https://fonts.google.com/specimen/Lilita+One | SIL OFL 1.1 | assets/fonts |
| Köpfe, Frisuren und Kopfsachen von 23 Bros, Waffen, Geschosse, Kleidung, Rucksack, Fäuste, Item-Icons, Geschütze, Helfer | selbst gebaut (Blender) | tools/weapon_art | eigen | assets/weapons, assets/wear, assets/items, assets/helpers, assets/sprites |
| Karten: Böden, Zäune, Umgebung, Planeten | selbst gebaut (Blender) | tools/map_art | eigen | assets/maps |
| Bro-Hof: Gebäude, Deko, Boden | selbst gebaut (Blender) | tools/map_art (render_yard.py, yard_floor.py) | eigen | assets/yard, data/yard_floor.res |

## Pflicht-Namensnennung (CC BY 3.0)
Icons von Lorc, Delapouite, Seregacthtuf, Skoll, Priorblue, Sbed, Lucasms, Willdabeast, Quoting, Faithtoken, Darkzaitzev, Rihlsul, Badges, Cathelineau, Carl Olsen, Caro Asercion, Zeromancer, Various Artists, John Redman, Guard13007, https://game-icons.net, https://creativecommons.org/licenses/by/3.0/
Änderungen (auch bei den Elite- und Bossbildern in assets/sprites/big_*.png): freigestellt, eingefärbt, mit Kontur versehen, zu Monstern zusammengesetzt.

## Bearbeitung
Geladene Assets sind nur zugeschnitten, skaliert, gedreht, eingefärbt und zusammengesetzt. Für Waffen, Kleidung, eigene Bro-Köpfe, Item-Icons und Karten gab es kein passendes Paket, sie sind mit Erlaubnis der Projektleitung in Blender gebaut (render.py, render_wear.py, render_items.py, Zuordnung mit build_index.py).
Der Gegnerbogen entsteht mit tools/compose_monsters.py, die Bros mit tools/compose_sprites.py, die Daten mit tools/build_content.gd.

Musik: teils nach OGG gewandelt, Stille am Anfang oder Ende abgeschnitten.

## Programmbibliotheken
| Name | Autor | Link | Lizenz | Ordner |
|---|---|---|---|---|
| GodotSteam GDExtension 4.24 (Steamworks 1.65), nur Windows und Linux 64 Bit | GP Garcia, Chris Ridenour und Mitwirkende | https://codeberg.org/godotsteam/godotsteam | MIT | addons/godotsteam |
| steam_api64.dll, libsteam_api.so (liegen GodotSteam bei) | Valve | https://partner.steamgames.com | Steamworks-Bedingungen von Valve | addons/godotsteam |
