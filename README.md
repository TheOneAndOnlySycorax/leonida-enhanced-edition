# Leonida Enhanced Edition

A payload that patches Grand Theft Auto VI on a jailbroken PS5 while the game runs: a higher frame rate with 120 Hz output, weather and
rain fixes, a radio station with your own music, camera and picture options, and a LEONIDA tab in the game's
settings. Focused on fixes and quality of life.

**For GTA VI versions 01.003.001 and 01.002.001.** Leonida checks the game first: on any other version, or
when another mod changed the code it checks, it changes nothing and says so in a notification.

- **01.003.001:** tested on `PPSA38500` and, in a shorter test, on `PPSA01547`. `PPSA29660` is not tested.
- **01.002.001:** tested on `PPSA38500` too, and a user played a test build on it for about 4 hours, on a PS5 Pro with
  firmware 14.00. See [GTA VI 01.002.001](#gta-vi-01002001).

**PS5 Pro:** users confirmed that Leonida works on a PS5 Pro with GTA VI 01.003.001, on firmware 13.60 and 14.42.

**Firmware:** tested on 13.00. Users confirmed 11.20, 13.60, 14.00, 14.23 and 14.42, and with a test build 11.60. Leonida is also made for
14.10 to 14.22 and 14.40, not tested yet. If something is wrong there, please open an issue and add the log. On any other firmware
above 14.23 it does not start, and no message comes.

**PS Store copies on firmware 14:** the console can lock the code of a GTA VI from the PS Store there. Leonida asks the console first,
leaves such a copy alone and says so in a notification about half a minute after the game has started. These copies are not supported.

**Video:** [Leonida Enhanced Edition 2.0.0 on YouTube](https://youtu.be/Dk9AVzvFB3M) (80 s, every main feature)

![Rain fix off and on](images/screens/rain-fix.jpg)

<table>
<tr><td><img src="images/screens/leonida-tab.jpg" alt="The LEONIDA tab"></td><td><img src="images/screens/custom-radio.jpg" alt="Custom radio"></td></tr>
<tr><td><img src="images/screens/color-filters.jpg" alt="Color filters"></td><td><img src="images/screens/atm-cash-steps.jpg" alt="ATM cash steps"></td></tr>
</table>

## Install

1. Download `leonida-ee.elf` from the [latest release](https://github.com/lowbit/leonida-enhanced-edition/releases/latest)
   (the release lists its SHA-256).
2. In [PS5 Payload Manager](https://github.com/itsPLK/ps5-payload-manager), upload it and add it to the autoload list
   after kstuff. Or add this source (Settings, Manage Sources) to install and update it from there:
   `https://github.com/lowbit/leonida-enhanced-edition/releases/latest/download/payloads.json`
3. Take any other GTA VI patch payload out of autoload: only one can run. [OpenLeonidaMenu](#openleonidamenu) can run beside Leonida.
4. Reboot, or load it from Payload Manager, then start GTA VI. A notification says how many patches went in.

Load it before GTA VI starts (autoload does that). Loaded later, 120 Hz, 40 FPS and Uncensored stay off and the Close
game fix comes too late. If a message says that Uncensored is not on this time, close GTA before a save loads and start it
again, or the save loses its items.

Updating while GTA VI runs with an older Leonida in it: close the game and start it again, or parts of the old version stay in it.

## Settings

- Set everything in the game: **Settings > LEONIDA**. Every option has a row. Rows that work live switch at once; the
  others say that they apply at the next game start. Your choices are saved in `/data/leonida-ee/`, so
  there is no need to edit any file. One exception: with Unlock Hidden Settings off the tab is gone from the next start, and
  `Unlock hidden settings=1` in settings.txt (or Custom radio on) brings it back.
- Weather and Time of Day are not saved: they start at Story and 0 in every game.
- Custom radio music: `/data/leonida-ee/radio/` (MP3, FLAC, OGG, WAV). Subfolders are playlists, each with an optional
  `cover.png` or `cover.jpg`. A `radio` folder on a USB drive or extended storage works too.
- Custom radio needs its own player, which Leonida starts on the home screen, while no game or app is open. If you switch Custom radio
  on in the game, or load Leonida while the game runs, close the game and wait for the message that Custom radio is ready.
  New songs are found at the next start of the game.
- Do not run HQ Cash Control together with Cash Steps. When Leonida sees it, it leaves the cash screens to it until GTA VI is
  started again.
- Log: `/data/leonida-ee/payload.log`. The five logs before it are `payload.log.1` to `payload.log.5`.

## Update check

Each time Leonida is loaded, it asks GitHub whether there is a newer version, and a notification says so if there is one. It asks on
the home screen only, never in a game. The date of the console has to be right, or the check finds nothing. The Update Check row in
**Settings > LEONIDA** switches it off, from the next time Leonida is loaded.

Leonida never sends anything about you, your saves or your game.

## GTA VI 01.002.001

Only for people who still play 01.002.001. On 01.003.001 you can skip this.

- Every option is in, Cash Steps and Cash Keypad too. If something is wrong, please open an issue and add the log.
- If the game crashes right after its start, the next start has everything off except the LEONIDA tab and the Close game fix. After
  that your options are back on. If you think one of them caused it, switch it on and then off in the tab during that start, and it
  stays off.
- Coming from 1.2.0: take 1.2.0 out of autoload and restart the console first.

## Features

| Feature | Default | What it does | Tested |
|---|---|---|---|
| 60 FPS | on | Removes the 30 fps cap. On a base PS5 at 1440p the game then runs at about 30 to 40 fps (measured); for a steady rate use 40 FPS. | Yes |
| 40 FPS | off | A steady 40 fps. Needs 120 Hz. Use 60 FPS or 40 FPS, not both. | Yes |
| 120 Hz | on | Switches the video output to 120 Hz so frames are paced evenly; needed for 40 FPS. With both 60 and 40 FPS off the output stays at 60 Hz. The screen must support it. | Yes |
| 1080p / 720p | off | Renders at a lower resolution for a higher frame rate. With 60 FPS on, one spot ran at 33 fps at 1440p, 44 at 1080p and 55 at 720p (measured). | Yes |
| PS5 Pro preset (TAA / PSSR) | off | The base PS5 graphics preset on a PS5 Pro, for more fps. Its row in the menu shows on a PS5 Pro only. | Not yet |
| PSSR auto exposure | off | PS5 Pro with PSSR: less sky flashing when driving fast. Its row in the menu shows on a PS5 Pro only. | Not yet |
| Weather fix | on | Covers a weather edge case that the main game does not: weather that a mission left stuck. For rain, use Rain Fix. While another mod menu is in the game it leaves a held weather alone. | Yes |
| Rain fix | on | Rain days really rain, under a dark, cloudy sky. Without it the forecast says rain but the sky and roads stay dry, because the season rain types have no rain clouds. The 01.003 game update did not fix this. | Yes |
| Water Sun Fix | off | The sun's path on water dims when clouds cover the sun. It can take about half a minute to show after you switch it on. | Yes |
| Weather | Story | Pick a weather by name, see [the list](#weather). Story = the game's own. The sky changes over about 20 seconds. A mission's weather goes first, and your pick returns after it. | Yes |
| Time of Day | 0 | 1 to 23 sets the clock to that hour at once, 0 leaves it alone. It also changes the clock during a mission, and saves keep the new time. | Yes |
| Close game fix | on for 01.002.001, off for 01.003.001 | Close Game after loading a save no longer hangs with CE-108255-1. GTA VI 01.003.001 closed without it in every test. A setting you already have stays as it is. | Yes |
| Remote Play vibration fix | off | Controller vibration over Remote Play. | Partly |
| First person | off | R3 + D-pad Right switches first and third person. | Yes |
| First Person Sights | off | In first person the game remembers whether you aimed down the sights: press R3 once while you aim, and every L2 after that uses the sights until you press R3 again. On foot only. Works with red dots too, scopes stay as they are. Switched live in the tab. | Yes |
| Freecam | off | R3 + D-pad Left: a free camera. The right stick follows the game's own setting Inverted Controls: Look. | Yes |
| Prone | off | Double-tap Circle on foot to lie down and crawl. One press of X puts you on your feet, one of Circle gets you up to a crouch. Aiming lifts you to a crouch too, so there is no shooting while lying. It works only where Circle makes you crouch. Switched live in the tab. | Yes |
| Gyro aim | off | Hold L2 on foot and turn the controller to aim. | Partly |
| FOV | on | Third and first person field of view, both live in the tab. | Yes (third person) |
| Ultrawide 21:9 / 32:9 | off | For ultrawide monitors set to stretch. | Yes |
| Unlock hidden settings | on | The LEONIDA tab and the game's hidden settings rows. The game saves what you change in its own hidden rows, and you cannot see them any more without Leonida. | Yes (the tab) |
| Color filter | off | Eleven color looks, with a strength row. | Yes |
| No Vignette, No lens flare, No Bloom | off | Picture options, switched live in the tab. | Yes |
| No Dark Edges, No depth of field, No Motion Blur, No Camera Shake | off | Picture options, switched live in the tab. The blur behind the radio wheel stays. | Yes |
| FPS Counter | off | The game's own hidden counter at the bottom of the screen: FPS and CPU, the average of each half second. CPU is the FPS the game's main thread alone would reach. If it is above FPS, the graphics or the frame limit hold the game back. GPU shows a dash: the game's own number for it is the frame limit most of the time. Switched live in the tab. | Yes |
| No Heat Haze | off | No shimmering air over hot roads and in the distance on hot days. Switched live in the tab. | Yes |
| No Yellow Tint | off | Takes the yellow-green tint out of hot summer days with a clear or hazy sky. Rain, storms, dark clouds, mist and normal sunny weather keep the game's colors. Switched live in the tab. | Yes |
| Skip intro logos | off | Skips the Rockstar logo movie. | Yes |
| Update Check | on | Says after the jailbreak when a newer Leonida is out. It installs nothing. See [Update check](#update-check). | Yes |
| No criminal profile | off | Crimes no longer push your criminal profile below zero. A bad reputation is set back to zero when a save loads, and the next save keeps that for good. A good one can still drop to zero. | Yes |
| No Relationship Loss | off | Losses no longer lower the relationship of Jason and Lucia. The story and the game's own limits still can. The game still shows its broken heart when a loss is held back. Switched live in the tab. | Yes |
| More Map Markers | off | Up to 60 markers of your own on the map instead of 10. Saves keep them, also without Leonida. With this off, new ones work again once fewer than 10 are left. It goes off by itself if the game runs short of map icons. Switched live in the tab. | Yes |
| Gore Dead Bodies | off | Limbs can still be shot off long after someone died. The game stops that after 10 seconds. | Yes |
| Dismemberment | 0 | Chance in percent that a bullet takes a limb or the head off. 0 = the game's own chance, 100 = every hit. | Yes (at 100) |
| Explosion Dismemberment | off | An explosion close to someone takes arms, legs and the head off. | Not yet |
| No Clothing | off | R3 + D-pad Up takes Jason's or Lucia's clothes off and puts them back on. | Yes |
| Uncensored | off | Only for the AU/NZ copy of the game (`PPSA38500`): brings back the three items it hides, for Jason and Lucia: Coke Baggie, Vitality Manifestick and Pure Manifestick. A Coke Baggie has the game's own effect: it fills your stamina, which then drains half as fast for 30 seconds, and it costs a quarter of your full health. It uses the animation of the smelling salts, because its own is not in this copy. The two Manifesticks come from Lucia's missions for Cellerica, and Basic Beach and The Lock Box sell both for $5 each. What they do is [below](#manifesticks). The pictures of all three are Leonida's own. Applies from the next start of the game. Loading a save while it is not on removes the ones you have, also without Leonida. Its row in the menu shows in the AU/NZ copy only. | Yes |
| Mandy Replaces Lucia | off | 01.002.001 only: play as Mandy instead of Lucia on new games and loaded saves. See [below](#mandy-replaces-lucia). | Yes (01.002.001) |
| Offline Store notice | off | Offline only: Store shows your text from `store.txt` instead of an empty page and a network error. | Yes |
| Allow recording everywhere | off | The game never pauses PS5 recording or blocks screenshots. | Yes |
| Smooth steering | off | Small stick movements steer more gently in vehicles. Hot-wiring gets the normal stick. | Yes |
| Cash Steps (was ATM cash steps) | off | Fixed amount steps with D-pad Left / Right, L1 / R1 and L2 / R2: $1, $100 and $1,000 at an ATM, $100, $1,000 and $10,000 in BuckMe. | Yes |
| Cash Keypad | off | Needs Cash Steps. Triangle at an ATM opens the number pad: type the amount you want. An amount the ATM does not allow changes nothing. | Yes |
| Custom radio | off | A Custom station with your own music, at a steady level. In the radio wheel: R2 / L2 skip, L3 next playlist. It shows its own picture there, or the cover of the playlist. Long titles take two lines. | Yes |
| Menu Music | 0 | Sound in the pause menu and on the map: 0 = the game's menu music, 1 = off, 2 = your radio plays on (silent if it was off). | Yes |

Limits of Menu Music on 2 (radio):

- Picked while the menu is open, it starts the next time you open the menu.
- After Photo Studio or the PS button it is silent until you close the menu.
- A new radio volume counts once you close the menu.

"Tested" is for `PPSA38500` 01.003.001 on a base PS5 (FW 13.00). `PPSA01547` got a shorter test on the same console. 01.002.001 got a shorter test on the same console, without the options that are new in 3.1.0 and 3.2.0. Yes: seen working or measured in the game.
Partly: switched on and checked in the game's memory or the log, not seen on screen.

### OpenLeonidaMenu

[OpenLeonidaMenu](https://github.com/jamesst20/OpenLeonidaMenu) and Leonida can run in the same game. Tested on 01.003.001 with its version 0.4.1
and everything in Leonida on that can be on together, Uncensored too. 0.4 worked as well, with Uncensored off.

- Load Leonida first, as always, and the menu when you are in story mode.
- Both use R3 + D-pad Right and R3 + D-pad Left. If you use First Person or Freecam, choose other buttons in the menu's own Settings:
  "Open menu: left button" on L1 (then L1 + R3 opens it), and R3 + D-pad Down for the quick wheel. Leonida's buttons cannot be changed.
- Pick the weather in one of the two.
- On 01.002.001 this is not tested. The game has less memory left there, so the menu may say that it could not be loaded.

### Limits

- ViceTuner and FGNG change the same places in the game as Leonida: use only one of them.
- 60 markers of your own on the map are the most the game has room for.
- Custom radio: right after the game has started, the picture in the wheel can be missing the first times you open it. When Leonida is loaded
  again in a running game, Custom is silent for about 10 seconds.

### Weather

- **Sky:** Sunny, Clouds, Summer haze, Overcast, Fog, Thick fog.
- **Rain:** Drizzle, Light rain, Rain, Heavy rain.
- **Storms:** Rain and thunder, Thunderstorm, Hurricane. Thunderstorm has the heaviest rain.
- Rain, Heavy rain and the storms have a closed sky here. In the game's own the clouds leave gaps, and the sun comes out for minutes.
- Light rain can take a few minutes until it begins. That is how the game makes it.
- Summer haze is yellow-green in the game too. No Yellow Tint takes that out.

### Mandy Replaces Lucia

- As a precaution, it is reccomended to back up your save before enabling the **Mandy Replaces Lucia** patch. 
- Once a save is written with the patch enabled, disabling it at a later time will not cleanly restore Lucia's original character model. 
- Currently, there is no easy method to restore Lucia's character model on an affected save other than using a save editor or loading a save from before the option was enabled. However, a fix for this issue is planned.

### Manifesticks

- In the kiosk, scroll down: the list shows three things at first, and the two sticks are the last ones.
- The game has no room for a price of the Pure Manifestick, so it takes the place of one part no shop is known to sell: an aerial mount for the Shifter. While
  Uncensored is on, that part has no price. If the log says "Pure stays out", only the Vitality Manifestick is sold.
- A stick is 12 puffs. Each one costs some health, a whole stick about a quarter of your full health.
- Each puff of Vitality gives back some stamina. Smoked to the end, it makes your stamina and focus bars longer. Pure does that for focus only.

## Building

`build/build.sh` builds everything in Docker; the output is `src/leonida-ee.elf`. Pushing a `v*` tag builds the
release on GitHub with the ELF and its SHA-256.

## Thanks

Thanks to everyone who contributed to Leonida Enhanced Edition. Third-party code and its licences:
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
