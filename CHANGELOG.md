# Changelog

## Krodin v1.2.0

Match recording and replays, real ping, accurate live damage, and a fix for the random shot when you spawn.

### New

- **Match replays.** Press **F9** to record a match you play or spectate, then watch it from the new **Replays** page: pause, change speed, skip around and switch between players. Recording stops by itself 10 seconds after the match ends. The files are small, stay on your PC and survive a crash.
- **Queue pop alert.** When your ranked match is found while you're tabbed out, Krodin plays a sound and flashes the taskbar. On Windows you get a notification too. Change it in Settings > Audio.
- **Real ping.** Krunker only shows about half of your real ping. Krodin now shows the real one, as a number in the Player List too. **If a ping looks twice as high as before, the connection hasn't changed.**
- **More console settings.** Almost everything in Settings now works from the console and cfgs too. See `cfg-samples/sample.cfg` for examples.
- **Converted Krunker cfgs include key binds.** This goes for the included player cfgs too, so running one also changes your keys.
- **Game FPS limit up to 5000.**
- **One Renderer setting** for OpenGL, Vulkan and DirectX 11.
- **HUD themes** can have a separate reload bar and centre the ammo.

### Fixes

- No more random shot when you spawn. Your first shot of each life now waits until your weapon is up, like in Krunker.
- You can leave Spectate and play without leaving the lobby.
- Live Damage is now almost always the same as Krunker's final number. A `+` means you joined late, so the real number may be higher.
- Spectating shows player names instead of "Player N".
- Alpha is blue and Bravo is red, like Krunker's end screen.
- Logging in with an email code works when joining asks for a CAPTCHA.
- The ranked map picker is gone, because Krunker's matchmaker ignored it.

### Faster

- DirectX 11 needs about a quarter less GPU time to draw the map (measured on an NVIDIA card).
- Less work for the HUD, nametags and map, with fewer frame spikes from nametags.
- NVIDIA Reflex now reaches FPS limits above 333.

### macOS and Linux

- **Experimental: support for macOS 14 and newer.** 1.1.0 needed macOS 27.2. We haven't been able to test it on macOS 14 itself yet, so tell us if something breaks.
- **Smoother on Mac.** New installs start with a 240 FPS limit, which stops stutters in windowed mode. Already using Krodin on Mac? Set **Settings > Video > Game FPS limit** to 240.
- The macOS app isn't notarized yet: on first launch, open **System Settings > Privacy & Security** and click **Open Anyway**.
- **Known issue on Linux:** pasting into text boxes may not work. Try **Left Ctrl+V**. A fix is planned.

If you said yes to automatic updates on Windows, Krodin offers this update the next time you start it. On macOS, Krodin offers it itself from your Applications folder. On Linux, download it from this page.

### Downloads

| | File |
| --- | --- |
| Windows installer | `Krodin-Setup-1.2.0.exe` |
| Windows zip | `Krodin-1.2.0-2c3d3e7.zip` |
| macOS (Apple Silicon) | `Krodin-1.2.0-macos-arm64.dmg` / `.zip` |
| Linux (x86-64) | `Krodin-Linux-1.2.0-2c3d3e7.tar.gz` |

`SHA256SUMS.txt` lists the checksum of every download.

## Krodin v1.1.0

HUD themes, HUD stretch, Krunker-accurate map colours, and more of Krunker's settings.

### New

- **HUD themes.** Restyle the HUD from a small Lua file, like a custom CSS. Three samples are included: **quake** (inspired by Reizu's Quake custom CSS), **cookies** (a port of Cookies' Krunker CSS) and **rot** (a port of Rot's Krunker CSS). Turn one on in the console with `cl_hud_theme cookies`. Themes live in `%LOCALAPPDATA%\Krodin\themes`.
- **HUD stretch.** Stretch the HUD to 4:3, 5:4 or 16:10 without a stretched resolution: Settings > HUD > Style > **HUD stretch**, or `cl_hud_stretch`.
- **Maps look like Krunker's.** Map blocks now get Krunker's shading and colour boost.
- **Krunker graphics settings** under Settings > Video > Quality: **Map Details**, **Old Shading**, **Antialiasing**, **Low Spec**, **No Textures** and **Weapons Shine**.
- **More Krunker settings:** Death Markers, Show UI, Show Score Counter, the Original end scoreboard, Wall Slide/Jump Lean, Speed Lines, Vignette, Tracer Offset, Hitmarker Anim Speed and a toggle option for the Tab leaderboard.
- **HUD elements** (ammo, health, timer, leaderboard, weapons) can be moved, scaled and hidden from the console. `hud_list` shows the settings.
- **Scripting.** Scripts can read your ammo and draw text on the HUD. An example ammo counter is included.

### Fixes

- Head to Head and live Damage and Accuracy carry on when a logged-in player rejoins, and no longer count warmup.
- The spectator bar shows kill streaks in Krunker lobbies.
- Mod installs retry when antivirus briefly holds the files.
- The lobby's **Customize** button matches the class box.

If you said yes to automatic updates on Windows, Krodin offers this update the next time you start it. On macOS, Krodin 1.0 in your Applications folder offers it itself. On Linux, download it from this page.

### Known issues

- **macOS** needs macOS 27.2 or newer, not 14 as the 1.0 notes said (1.0 too). A fix for older versions is in progress.
- The macOS app isn't notarized yet: on first launch, open **System Settings > Privacy & Security** and click **Open Anyway**.

### Downloads

| | File |
| --- | --- |
| Windows installer | `Krodin-Setup-1.1.0.exe` |
| Windows zip | `Krodin-1.1.0-0a5658d.zip` |
| macOS (Apple Silicon) | `Krodin-1.1.0-macos-arm64.dmg` / `.zip` |
| Linux (x86-64) | `Krodin-Linux-1.1.0-0a5658d.tar.gz` |

`SHA256SUMS.txt` lists the checksum of every download.

## Krodin v1.0.0

Krodin 1.0 runs on Linux and macOS as well as Windows. The game itself is the same as 0.9.3.

### New

- **Linux.** Download `Krodin-Linux-1.0.0-41ce532.tar.gz`, extract it anywhere and run `./krodin_client`. It runs on x86-64 Ubuntu 22.04 or newer, Debian 12, Fedora and Arch (including CachyOS), on Wayland or X11.
  - Install the libraries it needs first if your system lacks them (`README-TESTERS.txt` in the download has the command for your distro): GLFW 3, the Vulkan loader, and WebKitGTK 4.1 for **Login**.
  - `./install-desktop-entry.sh` adds Krodin to your application menu.
  - Your login is kept in your desktop keyring (GNOME Keyring, KWallet), or in a file only you can read when there is none.
  - Settings are in `~/.config/krodin`, logs in `~/.local/state/krodin/logs`, mods and scripts in `~/.local/share/krodin`. Settings > Gameplay > **Open logs folder** opens the logs.
- **macOS** (Apple Silicon: M1 or newer). Download `Krodin-1.0.0-macos-arm64.dmg` (or the `.zip`) and drag **Krodin** to Applications.
  - The app isn't notarized by Apple yet, so the first time you open it macOS blocks it: open **System Settings > Privacy & Security** and click **Open Anyway**. `README-MACOS.txt` in the download walks through it.

### Fixes

- **Clearer log hints.** Error messages that said "see logs/krodin.log" now say "see krodin.log (Settings > Open logs folder)", which is where the log actually is.

If you said yes to automatic updates on Windows, Krodin offers this update the next time you start it. On macOS and Linux, download 1.0 from this page. From 1.0 on, Krodin on macOS updates itself too when it's in your Applications folder; on Linux, download each new version from the releases page.

### Downloads

| | File |
| --- | --- |
| Windows installer | `Krodin-Setup-1.0.0.exe` |
| Windows zip | `Krodin-1.0.0-41ce532.zip` |
| macOS (Apple Silicon) | `Krodin-1.0.0-macos-arm64.dmg` / `.zip` |
| Linux (x86-64) | `Krodin-Linux-1.0.0-41ce532.tar.gz` |

`SHA256SUMS.txt` lists the checksum of every download, and the installer, the zips and the tarball each have a `.sha256` file beside them.

### Complete list of changes

- Native Linux build (x86-64, Wayland and X11) with Login through WebKitGTK and the keyring
- macOS build for Apple Silicon (Krodin.app, dmg and zip)
- Log hints in error messages point at Settings > Open logs folder


## Krodin v0.9.3-beta.1

Live damage and accuracy for comp, a head-to-head board, logging in with an email code, and Krunker's colour filters.

### New

- **Live Damage and Accuracy.** In comp, ranked and team lobbies the Tab board shows how much damage each player has dealt and their accuracy, updated live while you play or spectate. The end-of-match table shows them too. Your own numbers are exact; other players' numbers are worked out from what the game shows, and are marked with ≈. Turn them off with Settings > HUD > **Damage and accuracy**.
- **Head to Head.** Hold **J** in a team lobby, playing or spectating, to see each player's kills against each player on the other team, with their K/D and headshots against that player and each team's totals. You can rebind it under Controls > **Head to head**.
- **Log in with an email code.** Login now asks for your account's email, and Krunker emails you a 6-digit code to type in. No browser window needed. Accounts with two-factor authentication also work. **Log in with browser** is still there for username logins.
  - You stay logged in between launches, and the login renews itself.
- **Log in or out mid-match.** Logging in during a match as a guest switches that match to your account without leaving it. Logging out mid-match keeps you in the match as a guest (in ranked, the match stays on your account).
- **Krunker's colour filters.** **Saturation (In-game)** now has Krunker's full range, and **Color Hue (In-game)**, **Saturation (UI)** and **Color Hue (UI)** are new. All four are in Settings > HUD > Editing, as in Krunker (Saturation moved there from Visuals > Image), and they're imported and exported with Krunker settings.

### Fixes

- **Spawning as a guest.** Joining with your account and clicking Play straight away could put you in the match as a Guest. Krodin now waits for your account to load first.
- **Holding Backspace.** Holding Backspace in a menu text box now keeps deleting, instead of deleting one character.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Live Damage and Accuracy on the Tab board and end table in comp, ranked and team lobbies
- Head to Head board on J
- Email-code login without a browser window, with automatic renewal
- Logging in and out during a match
- Saturation and Color Hue for the game and the UI, as in Krunker
- No more joining as a Guest when clicking Play quickly after logging in
- Holding Backspace keeps deleting in menu text boxes

## Krodin v0.9.2-beta.1

Custom knife skins, glowing skins, Krunker-accurate UI scaling, and a fix for screen sharing in Fullscreen.

### New

- **Custom knife skins.** Pick them in the Melee Skin picker, where they're listed first under "Custom". Five come built in: **Galaxy Steelfang**, **Plasma Steelfang**, **Hackusate Ball**, **Codefall Ball** and **1Ad-dA0 Ball**.
  - Make your own: put a folder with a `skin.json` in `%LOCALAPPDATA%\Krodin\custom-skins\melee`. A skin can use one of Krunker's knife models or your own, with your own texture, one of Krunker's skin shaders and an optional glow. The README lists every option.
  - **Reload custom** in the picker loads new or changed skins without restarting.
  - Custom skins are cosmetic and only you see them, on your knife and in your loadout.
- **Glowing skins.** Weapon and knife skins that glow in Krunker now glow in Krodin too, pulse included. Turn it off with Settings > Effects > **Skin Glow**.

### Changes

- **UI scaling now matches Krunker.** The crosshair, nametags, health bars, hitmarker, damage indicators and the charge bar now come out the same size as in Krunker at the same UI Scale setting. Menus follow the UI Scale slider too, and the slider previews live. With UI Scaling off, Krodin follows your Windows display scale, like the browser does.
- **Team end-of-match board.** In team modes the end table is grouped by team, with each team's name, score and the winner's trophy. Players who left still show under their team.

### Fixes

- **Screen sharing in Fullscreen.** OBS Display Capture and Discord screen share now work with Display Mode set to Fullscreen on Vulkan.
- **Spectating objective scores.** When spectating Hardpoint, the Obj value on the player cards now updates, and modes without an objective no longer show Obj.
- **Raynb0w knife.** Its pattern now scrolls like in Krunker.
- **Spawning on Atomic.** Spawning in one area of Atomic could show a suicide message and leave you stuck as a ghost. That no longer happens.
- **F3 debug window.** Long lines no longer run into each other.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Custom knife skins, with five built in and a folder for your own
- Glow on weapon and knife skins, with a Skin Glow setting
- UI scaling matches Krunker, and menus follow the UI Scale slider
- Team-grouped end-of-match board
- Screen sharing works in Fullscreen on Vulkan
- Objective scores update while spectating
- Raynb0w knife pattern scrolls
- No more ghosting after spawning in one area of Atomic
- F3 debug window text no longer overlaps

## Krodin v0.9.1-beta.1

An automatic matchmaker, a debug window for everyone, more network stats, and a new ping graph.

### New

- **Find match (F6).** Press F6 in the menu, the pause menu or the end screen and Krodin scans Krunker's public lobbies and joins the best one for you. Press F6 again or Escape to stop.
  - **Lobby filters** (Settings > Gameplay > Matchmaker) choose the modes, maps and regions it may pick, with **All** and **None** buttons on each tab. Star a mode or map to prefer it, and the number shows its rank.
  - It also takes a minimum and maximum player count and a minimum time left, and can rank by player count before ping.
  - **Keep searching** retries every few seconds until a lobby fits.
  - A short scan animation shows the lobbies it checked and the one it picked. You can turn it off.
- **Debug window (F3).** The Performance, Network and Player panels are now in every build. They cover FPS and frame times, your connection's round trip, jitter and corrections, and your own position and movement, with Copy buttons for bug reports. Bind it in Settings > Key binds.
- **More network stats.** Show Network Stats (Settings > HUD) now also shows your real round trip to the game server, measured two ways, and how much data had to be resent.

### Changes

- **The ping graph is a line graph** instead of bars. It has reference lines and the current value at the end, and lost pings show as a break in the line.
- **Krodin uses less upload bandwidth in Krunker lobbies.**

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Find match (F6) with lobby filters, starred modes and maps, and Keep searching
- Debug window (F3) with Performance, Network and Player panels in every build
- Round trip and resent data in Show Network Stats
- Line-style ping graph
- Less upload bandwidth in Krunker lobbies

## Krodin v0.9.0-beta.1

Krunker's last three secondaries, teleporters, an anonymous mode, a chat box you can scroll, muzzle flashes and shell casings, and a tidier settings page.

### New

- **Zapper, Boulder and Compressor.** Krunker's three remaining secondaries. Zapper hits show the "xN" Zapped medal, the Zapped perk icon and the bite sound, like in Krunker.
- **Teleporters.** Maps with teleporters now send you through them the way Krunker does, including the exit direction and the momentum stop.
- **Muzzle flash and shell casings.** Guns flash at the barrel with Krunker's screen glow, and throw shell casings with their sound. The Sniper Rifle's scope flap is drawn and swings as you move. All of them follow Krunker's effect settings.
- **Every Krunker effect setting.** Settings > Effects now has all of Krunker's effect switches, plus screen shake (the Nuke shakes the screen, like in Krunker). Kill effects and explosions are separate settings.
- **Anonymous mode.** Hides everyone's real name on your screen, yours included. Players get random generated names for the lobby, and clan tags, levels, badges and names inside chat messages are hidden too. Turn it on in Settings > HUD > Privacy, or bind **Toggle anonymous mode**.
- **Chat box upgrades.**
  - Chat shows in the menu, where Krunker shows it (**Show chat in menu**, on by default).
  - The mouse wheel scrolls back through chat while you type, or over the chat in the menu, with a Krunker-style scrollbar.
  - When you've scrolled up, new messages (kills included) no longer pull you back down. Closing chat jumps back to the newest line.
- **K.P.D calls.** Level 5 and above can call the K.P.D on a player from the Player List, with Krunker's confirm popup, phone, ringing and answer.
- **Bombardment and Juggernaut Suit.** Bombardment bombs fall at Krunker's speeds with their smoke trails, and a player on a Juggernaut streak wears Krunker's Killstreak Suit.
- **Local Practice:** the Rocket Launcher and Noob Tube fire real projectiles, and the Crossbow's damage scales with how long you charged it, like Krunker.
- **A caster-style spectate screen.** While spectating you get a round strip and team scores at the top, a total kills box, a card for every player along the bottom with health, weapon, kills and deaths, and a bar for the player you're following. Chat sits above the left team's cards.

### Changes

- **A cleaner settings page.** The long explanations under settings are gone. Rest the mouse on a setting (or select it with Tab or a controller) and a short tooltip explains it. Only a few short warnings stay on the page.
- **Fewer INVALID VERSION kicks.** When Krunker changes the value that causes them, Krodin can now pick up the fix at startup, without waiting for a new release.
- **No more crashes while minimised.** Krodin no longer sends work to the graphics card while the window is minimised. This could crash some NVIDIA systems with Reflex on.
- **The game keeps running while you drag or resize the window.**
- **Damage indicators** no longer show arrows from the shots that killed you after you respawn.
- **The log file is now `krodin.log`** and records your graphics card, driver and Reflex state, which helps with bug reports.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Zapper, Boulder and Compressor, with the Zapped medal, perk icon and bite sound
- Teleporters
- Muzzle flash, shell casings and the Sniper scope flap
- All of Krunker's effect settings, screen shake, and Nuke screen shake
- Separate kill effects and explosions settings
- Anonymous mode (setting and bind)
- Chat in the menu, chat scrolling with a scrollbar, and scroll position kept on new messages
- K.P.D calls from the Player List
- Bombardment bomb speed and trails, and the Juggernaut Suit
- Local Practice: Rocket Launcher and Noob Tube projectiles, and Crossbow charge damage
- Caster-style spectate screen
- Settings explanations moved into tooltips
- Krunker protocol fix picked up at startup (INVALID VERSION)
- No graphics work while minimised
- Game keeps running while the window is dragged or resized
- Damage indicators cleared on respawn
- Log renamed to krodin.log, with graphics and Reflex details

## Krodin v0.8.0-beta.1

Krunker's lighting, six more weapons and killstreaks, weapon skins on every gun, spectating, and many more of Krunker's settings.

### New

- **Lighting that matches Krunker.** Maps are now lit the way Krunker lights them. Sunlit ground and walls are brighter and warmer, and fog thickens with distance the way it does in Krunker. Animated knife skins (such as Void Slicer and Galaxys) are drawn a little darker and more saturated, like Krunker.
- **More weapons and killstreaks in Krunker lobbies:**
  - The **Akimbo Pistol** and **Noob Tube** secondaries, which also appear in Gun Game.
  - **War Machine**, **Juggernaut** (the Minigun) and **Slimer** (shoot slime pads onto floors, walls and ceilings and bounce off them).
  - **Airdrop.** The crate falls and lands, and you claim it by holding the new **Interact** bind (G).
- **Gun Game.** Your weapon now changes when the game promotes you after a kill or sets you back after a melee death.
- **Weapon skins on every gun.** Skins that are double-sided, cut out or see-through now draw correctly, and skins that come with their own gun model (including the Shotgun's) show that model.
- **Spectating.** In lobbies that allow spectators, a **Spectate** switch in the lobby screen joins as a spectator.
- **Rejoin after a lost connection in custom comp lobbies.** If your connection to a custom comp lobby drops, Krodin rejoins the same game by itself and asks for your team again. Public lobbies and ranked are never rejoined.
- **All of Krunker's crosshairs.** Crosshair type now offers Off, Dynamic, Shapes, Layered, Image and Precision, and the throwing crosshair offers Shapes and Image. Imported Krunker settings use the same types.
- **The mouse wheel switches weapons**, like in Krunker. It's on by default, with Krunker's **Scroll Wheel Switches Weapons** and **Scroll Direction** options in Settings > Gameplay. Binding Scroll to an action turns wheel switching off, as in Krunker.
- **Network settings.** **Show Network Stats** (Settings > HUD) shows Krunker's packet panel, and **Lag Compensation** (Settings > Gameplay > Network) is sent to the server as Krunker sends it.
- **More of Krunker's settings:** **Nametag Scale**, **Dynamic HP Bars**, **Classic Medals**, and medal scale, position and colour. Show Ping now imports and exports with your Krunker settings.
- **Show own body.** A just-for-fun setting under Settings > Gameplay > View model: look down to see your own chest, belly and legs, like in CS2. Off by default (`cl_show_body`).
- **Capture the Flag** has a flag status box in the Krodin-style HUD.
- **New knives:** the Hackusate knife is drawn as Krunker's colour-cycling wireframe, and Ametwista, Carol Bell, Ginger Bread, Gingerblade and Snowpiercer are added.

### Changes

- **No more orange patches on the ground.** Flat ground and wall textures had blotchy rectangles of a slightly different colour. Textures now look exactly like Krunker's.
- **Health bars follow crouching at once.** When a player crouches or stands, their health bar now snaps to the new height instead of sliding, and it appears at full strength the moment they come into view.
- **Classic FFA:** no throwing knives (melee is a punch), and slide perks follow Krunker's rules.
- **Blaster bolts start at the gun's barrel** instead of the middle of your screen, so they no longer flash you on every shot.
- **Sensitivity is easier to find.** The main row is now called **Sensitivity (cm/360)**, and searching "hipfire" still finds it.
- **Joining is more reliable.** A single lost packet no longer makes a join fail with a timeout.
- **Expired logins no longer get stuck.** If your saved login has expired and you join as a guest, Krodin now joins as a guest instead of hanging after the browser helper loads the game.
- **The Bombardment bomb and the Kranked FFA countdown beep** were missing from release builds. They're included now.
- **Graphics driver reset reports** name the renderer that hit it and keep the reason Windows gave.

### Also included: the 0.7.1 to 0.7.5 patches

Coming from 0.7.0? These patches are part of 0.8.0 too:

- **Discord Rich Presence works on Windows**, an **Aspect ratio** setting, and experimental **Lua scripting** (0.7.1).
- **Classic FFA, Chaos Snipers, Kranked FFA, Capture the Flag, Kill Confirmed and Deposit** in Krunker lobbies, rockets drawn in flight, kill effects and medal settings (0.7.2).
- **Works with Krunker's newer build** again, with its weapon balance (0.7.3).
- **Weapon skins**, console cfg files with a Krunker settings converter, impact smoke and instant sniper zoom (0.7.4).
- **Fixed the Invalid Version issue**, Krunker's latest weapon balance, and an experimental **Direct3D 11 renderer** with automatic fallback (0.7.5).

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Map lighting and fog that match Krunker
- Akimbo Pistol and Noob Tube in Krunker lobbies
- War Machine, Juggernaut, Slimer and Airdrop killstreaks, with the Interact bind (G)
- Gun Game weapon promotions and setbacks
- Double-sided, cut-out and see-through weapon skins on every gun, and skins with their own gun model
- Spectate switch in lobbies that allow spectators
- Automatic rejoin for custom comp lobbies
- Off, Dynamic, Shapes, Layered, Image and Precision crosshairs, and Shapes and Image throwing crosshairs
- Mouse wheel weapon switching with Scroll Direction
- Show Network Stats and Lag Compensation
- Nametag Scale, Dynamic HP Bars, Classic Medals and medal scale, position and colour
- Show own body (cl_show_body)
- Capture the Flag flag status box in the Krodin-style HUD
- Hackusate wireframe knife and five new knives
- Fixed orange patches on ground and wall textures
- Health bars snap to crouch height and appear at once
- Classic FFA throwing-knife ban and slide perks
- Blaster bolts drawn from the barrel
- Sensitivity (cm/360) label
- Fixed joins failing after one lost packet
- Fixed joining as a guest with an expired login
- Bombardment bomb and Kranked FFA beep included in release builds
- Clearer graphics driver reset reports

## Krodin v0.7.5-beta.1

Krunker's latest update, plus an experimental Direct3D 11 renderer for GPUs that struggle with OpenGL or Vulkan.

### Fixes

- **Fixed the Invalid Version issue** after Krunker's latest update.

### Changes

- **Weapon balance follows Krunker's latest update:**
  - **LMG class (Spray N Pray):** health 190 → 180, LMG ammo 50 → 60
  - **Akimbo Uzi:** ammo 28 → 32, damage dropoff 11 → 13
  - **Semi Auto:** reload time 1350 ms → 1200 ms, fire rate 145 ms → 150 ms
  - **Blaster:** damage 48 → 45, ammo 16 → 20, projectile speed 1 → 1.1, wall jumps 3 → 2
  - **Assault Rifle:** damage dropoff 9 → 8

### New

- **Direct3D 11 renderer (experimental, Windows).** Turn on **Direct3D 11 Renderer** in Settings, next to Vulkan Renderer, then restart Krodin. You can also start Krodin with `--d3d11`. It needs a GPU with Direct3D 11.1. It is off by default, and NVIDIA Reflex still needs Vulkan.
- **Automatic fallback.** If your GPU can't start OpenGL 4.5 (or Vulkan), Krodin now switches to Direct3D 11 by itself instead of failing to open, and shows a short notice. Updating your GPU driver may fix it.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Fixed the Invalid Version issue after Krunker's latest update
- Weapon and class balance from Krunker's latest update (LMG, Akimbo Uzi, Semi Auto, Blaster, Assault Rifle)
- Experimental Direct3D 11 renderer (setting and --d3d11)
- Automatic Direct3D 11 fallback when OpenGL 4.5 can't start

## Krodin v0.7.4-beta.1

Weapon skins, console cfg files and a Krunker settings converter, plus impact smoke and a sniper zoom setting.

### New

- **Weapon skins.** Pick a skin for your weapon in the Loadout tab: click **Primary** or **Secondary**, then choose a skin from the list (or Default). Skins of Relic rarity and above are available for six weapons: the Sniper, Assault Rifle, SMG, Revolver, LMG and Semi Auto. Your pick shows on your own weapon in Krunker lobbies, Local Practice and the Loadout preview. In Krunker lobbies you also see the skins other players wear on these weapons.
  - Other players can't see your skin yet.
  - About half of Krunker's skins can't be drawn yet and fall back to the normal weapon.
  - Skins are downloaded from Krunker's asset server the first time they are used and cached, so a skin can appear a moment after you pick it.
- **Console cfg files and a Krunker settings converter.**
  - The developer console (turn it on in Settings > Gameplay) has many more variables, so most of what you can change in Settings now has a console command: mouse and sensitivity, FPS and video, audio, weapon view (position, FOV, bob, which weapons show), crosshair, throw crosshair, hitmarker, HUD, scope, chat, shadows and lighting, trails, tracers and impact holes. `cvarlist` lists them and `help <name>` explains one.
  - `exec <name>` runs a cfg file from the cfg folder, and a file called `autoexec.cfg` in that folder runs every time Krodin starts. autoexec.cfg only runs while the developer console is turned on. The cfg folder is `%LOCALAPPDATA%\Krodin\settings\cfg` (in a portable install it is the `cfg` folder next to Krodin.exe).
  - **`cfgconvert`** turns your Krunker settings into a cfg. In Krunker, open Settings > Export and save the text as a file in the cfg folder. Then in the console run `cfgconvert <file> [name]` and `exec <name>`. It prints what it converted and what it skipped, and never overwrites a file unless you add `--force`. Text values (like image links) and key binds are not copied, and a render scale above 100% is capped unless you add `--allow-high-render-scale`.
  - The zip has a **cfg-samples** folder. `sample.cfg` is a documented template, and `players` has cfgs converted from five players' Krunker settings. Nothing copies them for you: copy the one you want into the cfg folder and run `exec sample` (or `exec <name>`).
- **Console text size.** The console text was small. Hold **Ctrl** and scroll the mouse wheel, or press **Ctrl +** and **Ctrl -**, to resize it (**Ctrl 0** resets). There is also a **Console text size** slider under Settings > Gameplay > Developer console, and a `con_scale` variable.
- **Impact smoke.** Bullets that hit a wall now throw up Krunker's small puffs of smoke, together with the bullet hole. It follows the Impact holes setting.
- **Hit sounds on Krodin servers.** Hitting a player plays the hit sound, and a headshot kill plays the crit sound. A non-lethal headshot still plays the normal hit sound for now; telling those apart comes later.

### Changes

- **Sniper zoom is instant now, like Krunker.** Scoped weapons used to ease into the zoom. They now snap to full zoom the moment you finish aiming, as in Krunker. If you liked the old animation, turn on **ADS zoom animation (scoped weapons)** in Settings > Gameplay > View model (`cl_ads_zoom_anim 1` in the console). It is off by default.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Weapon skins for the Sniper, Assault Rifle, SMG, Revolver, LMG and Semi Auto (Relic and above), drawn on other players' weapons in Krunker lobbies
- Skin picker for Primary and Secondary in the Loadout tab, used on your own weapon and the Loadout preview
- Skins downloaded on first use and cached
- Impact smoke puffs where bullets hit
- ADS zoom animation setting (cl_ads_zoom_anim), off by default for Krunker's instant sniper zoom
- Console text size (con_scale, Ctrl + wheel, Ctrl + and Ctrl -)
- Many new console variables for the Settings menu's values
- Sample cfg files (cfg-samples in the zip) and the Krunker settings to cfg converter
- cfgconvert console command
- Hit sound and crit sound on Krodin servers

## Krodin v0.7.3-beta.1

Hotfix for Krunker's latest update, plus its weapon balance changes.

### Changes

- **Works with Krunker's newest build again.** Krunker changed how the game talks to its servers, and with 0.7.2 you could be kicked a few seconds after joining. Update to this version to play on Krunker's current servers.
- **Krunker 10.0.9 weapon balance.** The LMG class has 190 HP and fires every 130 ms. The Akimbo Uzi class has 100 HP and its damage drops off less (11). The Assault Rifle's damage drops off slightly more (9). The Blaster does 48 damage and reaches 700.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Followed Krunker's new network packet counter
- LMG, Akimbo Uzi, Assault Rifle and Blaster balance from Krunker 10.0.9

## Krodin v0.7.2-beta.1

More live Krunker game modes, plus rockets, kill effects and medal settings.

### New

- **More live game modes.** Krunker's rules and HUD now work in these lobbies:
  - **Classic FFA, Chaos Snipers and Kranked FFA** play with their own movement, weapon and health rules. Kranked FFA has its countdown and bonus speed, reload and fire rate.
  - **Capture the Flag** shows the flags, their markers, the status lines and the action-feed lines.
  - **Kill Confirmed and Deposit** show tags, the carried-tags box and the Deposit markers.
- **Rockets and streak bombs are drawn in flight**, so you can see them coming.
- **Kill effect.** A puff of smoke appears where other players die, and explosions throw lit debris.
- **Medals settings.** **Show Medals** and **Play Medal Sounds** are new options.

### Changes

- **One "Kill and explosion effects" switch** now controls both the kill effect and explosions.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Live Classic FFA, Chaos Snipers and Kranked FFA rules and HUD
- Live Capture the Flag
- Live Kill Confirmed and Deposit
- Rockets and streak bombs drawn in flight
- Kill effect smoke and lit explosion debris
- Show Medals and Play Medal Sounds settings
- One Kill and explosion effects switch

## Krodin v0.7.1-beta.1

Discord Rich Presence now works, an aspect ratio setting, and experimental Lua scripting.

### New

- **Aspect ratio override.** Settings has a new **Aspect ratio** option, also available as the `cl_aspect` console variable. Pick a ratio and the game is drawn at it and stretched to fill your window. Extreme values like 2:1 work. Menus and the HUD aren't stretched.
- **Lua scripting (experimental).** Krodin can run small Lua scripts that change cosmetic things on your own screen: add console commands, tint the sky, and adjust a few crosshair, readout and volume settings. Scripts can't see other players, read your input, or touch files or the network. They're off until you turn them on with `script_enable`, and a sample (`sky_color`) is included. **This is experimental: commands and the API may change between versions.** Documentation is in the `docs\scripting` folder next to Krodin.exe. Turn on the developer console (Settings > Gameplay) to use it.

### Changes

- **Fixed Discord Rich Presence on Windows.** It didn't connect to Discord at all in 0.7.0. It does now, and your profile shows what you're doing in Krodin. Turn it off in Settings > Gameplay > **Discord Rich Presence**.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Fixed Discord Rich Presence not connecting on Windows
- Aspect ratio override (Settings and `cl_aspect`)
- Experimental Lua scripting with a sky colour sample and documentation

## Krodin v0.7.0-beta.1

Menus close with Esc or a click outside, Discord Rich Presence, Krunker's end screen after a disconnect, and the Invalid Version fix.

### New

- **Esc and clicking outside close menus.** Esc closes the topmost menu, one layer at a time, and a click outside a panel or popup closes it too. Confirm dialogs treat closing as Cancel. On Home, Esc still resumes the game.
- **The end screen stays after Krunker disconnects you.** When a comp or ranked game ends and Krunker shows its Disconnected message, press **Esc** to show the leaderboard again, and Esc again to hide it. A new join clears it.
- **Discord Rich Presence.** Your Discord profile now shows what you're doing in Krodin: in the menu, in Local Practice, in a Krunker lobby or in a queue match, with the round and score. It never includes names, addresses or invites. Turn it off in Settings > Gameplay > **Discord Rich Presence**.
- **Wallbangs and collaterals in Local Practice.** Shots can pass through thin walls and objects the way they do in Krunker, with each weapon's own pierce, and damage falloff follows Krunker's for direct hits too.

### Changes

- **Fixed the Invalid Version issue.** Krunker lobbies no longer kick you a few seconds into a game after Krunker's update.
- **Your own name instead of "You".** The scoreboard, chat and lobby lists show your name instead of "You".
- **Queue matches show up everywhere.** The queue match pop-up now appears in Local Practice, in Krunker lobbies and mid-game too. A new **Join a queue match** box on the Discord page takes the join line from the bot's Join info button and joins it. If the queue can't be reached, the page says so and offers Retry now.
- **Mods over 64 MB are refused.** A mod with a file larger than 64 MB once unpacked is no longer installed, instead of filling your disk or failing with a texture error.

### Also included: the 0.6.1 to 0.6.8 patches

Coming from 0.6.0? These patches are part of 0.7.0 too:

- **Click to Play** in comp and ranked, as in Krunker, with no reason text in the menu (0.6.1).
- **Ping graph** (Settings > HUD > Performance), and no weapon visibility chat messages (0.6.2).
- **Player badges** on the boards, a **crosshair Scale** slider, clicking off the Player List closes it, the knife pull-out sound, and a clear message instead of a freeze when the graphics driver stops responding (0.6.3).
- **Animated knife skins** (Void Slicer, Redux, Plasma Ball, Galaxys, Void Fractured), other players hold their knife properly, and the kill cam shows the gun that killed you (0.6.4).
- **Developer console** (Settings > Gameplay, backtick), **team location ping** on middle mouse, Krunker's health regen and respawn in Local Practice, and a separate Next map bind (M) (0.6.5).
- **Custom team names** on the scoreboard and HUD, and enemy health bars that vanish at once behind cover (0.6.6).
- **Mods window scrolling** works wherever the mouse is (0.6.7).
- **Link Discord** for the Krodin queue (it joins your match by itself), other players' arms after shooting, no weapon flicker when switching, and team pings that land on the floor on Hardpoint sites (0.6.8).

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Esc and clicking outside close the topmost menu
- Esc shows and hides the end-screen leaderboard after Krunker disconnects you
- Discord Rich Presence with an off switch in Settings > Gameplay
- Wallbangs, collaterals and Krunker's damage falloff in Local Practice
- Fixed the Invalid Version issue
- Your own name instead of "You" in the scoreboard, chat and lobby lists
- Queue match pop-up in every state, a Join a queue match box and a retry on the Discord page
- Refuse mod files over 64 MB

## Krodin v0.6.8-beta.1

Link Discord for the Krodin queue, plus fixes for other players' arms, weapon switching and team pings.

### Changes

- **Link Discord.** A new Link Discord button under Local Practice connects Krodin to your Discord account for the Krodin queue. Once linked, when your queued match is ready, Krodin joins it by itself. Use Unlink to switch accounts.
- **Other players' arms look right again.** Another player's right arm could sink into their body after they fired, or they could get stuck with their arms raised. Shot recoil now only moves your own view model, and it settles back as it should.
- **No more weapon flicker when switching at high ping.** On Krodin servers, switching weapons with high ping could make your gun flick back and forth until the server caught up. The switch now happens once and stays.
- **Team pings land where you aim on Hardpoint sites.** Pinging on or inside a Hardpoint site put the marker on the site's invisible outline. It now lands on the floor, as in Krunker.
- **Accurate ping on Krodin servers.** The ping shown on Krodin servers is now your real round trip, without the extra jumps it used to show.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Link Discord under Local Practice; linked clients join their queued match automatically
- Other players' arms no longer sink into their body or stay raised after shooting
- Krodin servers: weapon switches no longer flicker at high ping
- Team pings pass through Hardpoint sites and bomb sites to the floor
- Krodin servers: the displayed ping is the real round trip

## Krodin v0.6.7-beta.1

A small patch for scrolling in the Mods window.

### Changes

- **Mods window scrolls reliably.** Scrolling the Installed and Search lists now works wherever the mouse is. Before, it did nothing while the mouse was over a mod's name or details, which happened more often the more mods you had downloaded.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Mods: the Installed and Search lists scroll with the mouse over a mod's name or details

## Krodin v0.6.6-beta.1

A small patch for custom team names and enemy health bars.

### Changes

- **Custom team names.** When the host of a custom game or comp lobby renames the teams, Krodin now shows those names on the scoreboard, the team picker, the HUD and the end screen, as Krunker does. Before, Krodin always showed the default team names.
- **Enemy health bars disappear at once.** When an enemy goes behind cover, their health bar and name now vanish immediately instead of lingering and fading out. They still fade in briefly when the enemy comes into view.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Custom games and comp lobbies: the host's team names now show instead of the defaults
- Enemy health bars and names hide as soon as the enemy is out of sight (no fade-out)

## Krodin v0.6.5-beta.1

A patch that adds a developer console and team location pings, makes health regen in Local Practice work like Krunker's, and fixes several visual bugs.

### Changes

- **Developer console.** Turn it on in Settings > Gameplay > **Enable developer console** (off by default), then press **`** (backtick) to open it, like in Valve games.
  - Type `help` for the list of commands and `find <text>` to search them.
  - Commands such as `sensitivity`, `fov`, `fps_max`, `cl_showfps` and `net_graph` change the same settings as the menu.
  - `bind`, `alias` and `exec` work, and `cfg/autoexec.cfg` runs at startup.
  - `connect`, `retry`, `disconnect` and `status` are there too.
- **Next map in Local Practice has its own bind.** It used to be the backtick, which now opens the console. The new default is **M**, and you can change it under Key binds > **Next map (Local Practice)**. It only works while you're in game, not while you're typing in the menu.
- **Team location ping.** Press **middle mouse** in Krunker ranked and comp lobbies to mark a spot for your team, as in Krunker. You can rebind it under Key binds > **Ping position (Ranked / Comp)**.
- **Krunker's health regen in Local Practice.** Health now regenerates in steps every half second, after 5 seconds without taking damage, the way Krunker does it. Before, it healed smoothly at about twice Krunker's rate. Respawning also follows Krunker: it happens automatically after 2.8 seconds, and Escape holds it.
- **No more nameplate flash on spawn.** Enemy health bars and names no longer flash for a split second when you spawn.
- **Frontier.** Around the third hardpoint, nameplates no longer show through walls.
- **Knife throws.** Other players' arms no longer come off during a knife throw wind-up.
- **Player List.** It no longer shows empty rows with no name.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Developer console: Settings > Gameplay > Enable developer console, opened with backtick; settings commands, bind, alias, exec, autoexec.cfg
- Local Practice: Next map is now a bind (default M) instead of backtick
- Team location ping (middle mouse) in Krunker ranked and comp lobbies
- Local Practice: Krunker's stepped class health regen and 2.8 s automatic respawn
- Enemy nameplates no longer flash when you spawn
- Frontier: nameplates no longer show through walls near the third hardpoint
- Other players' arms stay attached during a knife throw wind-up
- Player List: no empty rows with no name

## Krodin v0.6.4-beta.1

A patch with Krunker's animated knife skins and a fix for how other players hold their knife.

### Changes

- **Animated knife skins.** Five knife skins now show their animated Krunker effects instead of a plain texture: **Void Slicer** (purple plasma), **Redux**, **Plasma Ball**, **Galaxys** and **Void Fractured**, whose blade cycles through a moving fractal. They work with both Vulkan and OpenGL.
- **Other players hold their knife properly.** Other players' knives now sit in their right hand with Krunker's arm pose and swing animation, instead of floating in front of raised, empty arms.
- **Kill cam shows the gun that killed you.** While you watch the kill cam, your killer now holds the weapon they killed you with, as in Krunker. Before, if they switched to their knife right after the kill, you saw a knife.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Knife skins: animated shader effects for Void Slicer, Redux, Plasma Ball, Galaxys and Void Fractured
- Other players: knife held in the right hand with Krunker's third-person pose and melee animation
- Kill cam: the killer keeps the weapon they killed you with

## Krodin v0.6.3-beta.1

A patch with player badges, crosshair scaling and fixes players asked for.

### Changes

- **Player badges.** Krunker's badges now show next to names on the leaderboard, the Tab board and the end-of-match table, as in Krunker: verified, premium and featured icons, the player's badge and their ranked rank on the boards that show it.
- **Crosshair scale.** A new **Scale** slider (Settings > Gameplay > Crosshair) makes the whole crosshair bigger or smaller, from 0.1 to 2 in steps of 0.1. It works for every crosshair type, image crosshairs included.
- **Click off the Player List.** Clicking outside the Player List now closes it, like Krunker. Esc and the Player List key still close it too.
- **Knife pull-out sound.** Pulling out your knife now plays Krunker's equip sound (not while aiming, and not after you have thrown it).
- **No stray headshot sound from mods.** Applying a mod or resetting to default no longer replays the last headshot kill sound.
- **No more endless freeze when the graphics driver stops responding.** If the GPU stops answering for 10 seconds (seen on some Intel laptops with Vulkan), Krodin now saves a report, tells you the GPU stopped responding and closes, instead of freezing in fullscreen until you end it from Task Manager. If it happens to you, updating your graphics driver or switching Graphics API to OpenGL may help; please send the logs folder with your report.
- **No countdown at the end of warmup.** In comp and ranked lobbies the 3, 2, 1 announcer no longer plays when warmup ends, as in Krunker. The countdown before the match starts is unchanged.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Leaderboard, Tab board and end table: Krunker player badges
- Crosshair: Scale setting (0.1 to 2)
- Player List: click outside to close
- Audio: knife equip sound on pull-out
- Mods: applying or resetting a mod no longer replays the last kill sound
- Comp and ranked: no announcer countdown at the end of warmup
- Vulkan: a GPU that stops responding closes the game with a report instead of freezing it

## Krodin v0.6.2-beta.1

A small patch with a ping graph and a quieter chat.

### Changes

- **Ping graph.** A new **Ping graph** setting (Settings > HUD > Performance, off by default) shows your round trip time over the last minute under the FPS and ping lines, like Valorant's network stats. Each bar is coloured like the ping text (green, yellow, red), and the header shows the current value, average, maximum and jitter, plus packet loss when there is any. Combined with Show Ping you get text only, graph only or both. It works in Krunker lobbies and on Krodin servers.
- **No more weapon visibility chat messages.** Toggling weapon visibility no longer posts "Primary/Secondary/Melee weapon shown/hidden" in chat, as in Krunker. The toggle still works and is still saved.
- **Krodin servers:** other players' legs now animate and their leg hitboxes follow the legs, hitboxes no longer grow while a player moves, and remote players stay smooth from the start at high ping. Krodin servers need this version to join.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- HUD: optional ping graph with average, maximum, jitter and loss
- Weapon visibility toggle: no chat message
- Krodin servers: leg animation and leg hitboxes for other players, no moving hitbox padding, smoother start for remote players at high ping

## Krodin v0.6.1-beta.1

A small patch: the comp and ranked menu now plays like Krunker's, with Click to Play instead of a Play button.

### Changes

- **Click to Play in comp and ranked.** The Play button is gone. As in Krunker, a pulsing **CLICK TO PLAY** sits between the two team lists, and a click on empty space between the class bar and the bottom buttons plays. The class tiles, Join Team and the bottom buttons still do what they did.
- **No more reason text.** The menu no longer shows lines such as "Choose a team to enter game" or "This class has no secondary weapon". If you can't play yet, for example before choosing a team, a click simply does nothing.
- **Enter no longer plays** in the comp and ranked menu, since there is no Play button to press.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Comp and ranked menu: Click to Play instead of a Play button, pulsing about its centre

## Krodin v0.6.0-beta.1

A new menu that looks like Krunker's, plus fixes for comp lobbies, the killfeed and the Player List.

### New

- **Krunker's main menu.** The lobby screen now has Krunker's layout:
  - the top bar with your account and Settings;
  - the menu list on the left;
  - the Quick Match, Ranked, Host Game and Find Game cards;
  - the class and weapon footer;
  - the match strip;
  - **Click to Play**.
- **Quick Match** joins the best public lobby for you.
- **Customize** opens a new loadout window with Krunker's class cards and loadout tab:
  - a 3D preview of your character;
  - class portraits and class levels;
  - your melee skin shown as a 3D render of the knife.
- **Streak kills in the killfeed.** Streak kills now show the streak's picture (Nuke, Airdrop and the rest) instead of no icon. The HUD's streak boxes show the pictures too.

### Fixes

- **Comp and ranked: no more "Game in progress" on every spawn.** Krodin no longer sends a class change that comp and ranked servers refuse mid-match.
- **The Player List no longer piles up.** Players who leave are taken off the Player List and the Tab board, and are listed again if they rejoin.
- **Tab works on the death screen.** Holding Tab during the death screen and killcam now draws the leaderboard on top instead of behind.
- **Less clutter.** Messages Krunker doesn't show are gone: verification prompts, the respawn cooldown, and Match Over.

### Also included: the 0.5.1 to 0.5.3 patches

Coming from 0.5.0? These patches are part of 0.6.0 too:

- **Player List** (Alt by default, rebindable): everyone in the lobby with ping, clan tag, a host star and search, and a vote kick from the list.
- **Vote kick and forfeit votes**, with the Vote kick [Yes] / [No] keys (1 and 2 by default) and /ff in chat.
- **Objective markers in Hardpoint**, with Objective Opacity and ADS Objective Opacity.
- **Krunker's game messages**: the mode name, Overtime, +60 Seconds, Switching Sides and the lead, plus the server's status line.
- **"[R] Reload" prompt** when your magazine is empty.
- **Connection warning** under the FPS and ping display for high ping, stalled packets or a lost connection.
- **Chat command replies** (such as /c) show in chat.
- **Settings profiles**: keep several sets of game settings and switch from the top of Settings.
- **Mouse flick and Flick clamp settings removed.**
- **Local Practice** offers every map again after you leave a lobby.
- **No console window** next to the game.
- **A clear message instead of a silent close** when the GPU is too old or has no driver.
- **No usernames in logs**: your user folder is written as `C:\Users\<user>`.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Krunker-style main menu, Quick Match and loadout window with a 3D character
- Streak pictures in the killfeed and on the HUD
- Skip the refused class change on comp and ranked respawns
- Remove players who left from the Player List and Tab board
- Draw the Tab board over the death screen and killcam

## Krodin v0.5.3-beta.1

A small patch on top of `v0.5.2-beta.1`.

### Fixes

- **No more silent close on older or driverless graphics.** If neither Vulkan 1.3 nor OpenGL 4.5 is available, Krodin used to close without a word. It now shows a message saying why:
  - **A GPU below Krodin's minimum** is named with its OpenGL version (for example Intel HD Graphics 4600, which stops at OpenGL 4.3).
  - **A PC with no graphics driver** is asked to install one.
  - The details also go to the logs folder.
- **No usernames in logs.** Logs and crash reports now write your Windows user folder as `C:\Users\<user>`, so you can share them without showing your account name.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Explain a missing or too-old GPU instead of closing silently
- Write the user folder as `<user>` in logs and reports

## Krodin v0.5.2-beta.1

A patch on top of `v0.5.1-beta.1`, with new in-game UI from Krunker and a few fixes.

### In game

- **Player List.** Press Alt, Krunker's default key, to open Krunker's Player List. You can rebind it under Settings > Key binds > Interface.
  - It shows everyone in the lobby with their ping, clan tag, a star for the host and a search box.
  - From the list you can start a vote kick, under Krunker's rules.
- **Vote kick and forfeit.** Krunker's vote kick box, with the Vote kick [Yes] / [No] keys (1 and 2 by default). Type /ff in chat for the forfeit vote.
- **Objective markers.** In Hardpoint, the active objective is marked on screen, with "Next" shown near the end of each rotation, as in Krunker. Krunker's Objective Opacity and ADS Objective Opacity settings (Settings > HUD) control them.
- **Game messages.** Krunker's centre banners appear for:
  - the mode name when warmup ends;
  - Overtime and +60 Seconds;
  - Switching Sides;
  - who is in the lead.

  The server's status line ("waiting for players" and similar) shows too.
- **Reload prompt.** "[R] Reload" appears when your magazine is empty, using your reload key.
- **Connection warning.** A small warning under the FPS and ping display shows when your ping is high (150 ms and up), when packets stop arriving, or when the connection is lost. This is Krodin's own design. Krunker only colours the ping number.
- **Chat command replies.** Replies to chat commands such as /c now show in chat.

### Settings

- **Settings profiles.** Keep more than one set of game settings and switch between them from the top of Settings. Display and graphics settings are not part of profiles.
- **Flick clamp removed.** The Mouse flick and Flick clamp settings are gone. Values imported from Krunker are still kept, so exporting writes them back unchanged.

### Fixes

- **Local Practice after a lobby.** Leaving a lobby and starting Local Practice no longer keeps you on the lobby's map; every map can be picked again.

If you said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Player List window and its bind (Alt)
- Vote kick and forfeit votes, with the Vote kick [Yes] / [No] binds
- Objective markers in Hardpoint, with Objective Opacity and ADS Objective Opacity
- Krunker's game messages, the reload prompt and a connection warning
- Show chat command replies in chat
- Settings profiles
- Remove the Mouse flick and Flick clamp settings
- Restore every Local Practice map after leaving a lobby

## Krodin v0.5.1-beta.1

A very small patch on top of `v0.5.0-beta.1`.

### Fixes

- **No more console window.** Krodin no longer opens a black console window next to the game. Logs are still written to the logs folder (Settings > Gameplay > Open logs folder).

If you are on 0.5.0 and said yes to automatic updates, Krodin offers this update the next time you start it.

### Complete list of changes

- Build Krodin.exe without a console window

## Krodin v0.5.0-beta.1

A feature release on top of `v0.4.2-beta.1`. The first part covers what is new in 0.5.0, then a recap of what 0.4.1 and 0.4.2 added since 0.4.0, then the complete list.

### Updates

- **Krodin can now update itself.** On first open it asks whether to check for updates automatically. If you say yes, it offers each new release when you start the game, patches included, and installs it for you. You can change this any time in Settings > Gameplay, which also has a "Check for updates" button.
- Every download is checked against its published SHA-256 before it is installed.

### Matches

- **Map voting.** At the end of a match you can vote for the next map from a set of map cards, as in Krunker. The counts update live, and you can change your vote.
- **Narrator countdown and match-found sound.** The "5, 4, 3, 2, 1" narrator and the ranked match-found sound now play. They were missing from earlier downloads, together with the melee skin equip sound.
- **Sawed Off** holds 2 shells, not 3.

### Death screen

- **Rebuilt to match Krunker's**: the same layout, the killer's skins and player card, the art, the background blur and the shadows.

### Settings

- **Changes apply instantly.** There is no Save button any more, just Close.
- **Editing a value keeps its text.** Clicking a field that says 0.5 no longer makes you retype it.
- **Sliders move in Krunker's steps** (for example FOV by 5, volume by 0.01). A value you type keeps its full precision.
- **Image hitmarkers.** Settings > Hitmarker > Hitmarker image takes a link or a local file, and works like Krunker's custom hitmarker.
- **Show Movement Speed.** Krunker's speed display (current and max) with its position, scale, opacity and colour settings, under Settings > HUD.

### Maps

- **Breakable objects** can be destroyed and come back, as in Krunker (Site, Kanji, Lagoon).
- Every hosted model the maps use is now drawn.

### Sound

- **Long Nuke and siren sounds from mods** now fade out after a few seconds instead of playing to the end.

### Since 0.4.0 (from 0.4.1 and 0.4.2)

- **No login needed to join.** Invite links and the Servers page join you as a guest when you aren't logged in. Hosting still needs a Krunker account.
- **Killstreaks.** Streak slot binds (1, 2 and 3 by default) call in earned streaks, including the Nuke with Krunker's siren, blast and flash.
- **End screen.** Chat works there, each player shows their last class icon, Escape switches between the results and the menu, and Krunker's current Victory and "ENDED" titles are used.
- **Clan tags** on nametags, the leaderboard, the scoreboard and the end tables, in Krunker's format.
- **Maps.** Lumber's trees, Piazza's arches, Eterno Simulator's hosted textures, Kanji's launch pads and light cones, and sky domes everywhere.
- **Mod sounds** that were silent now play, including MP3Gain-tagged files and AAC or Ogg files renamed to `.mp3`.
- **Fixes.** The missing K/D and end-screen icons are back, your account name updates right after joining, and the FPS counter counts above 4096.

### Complete list of changes

- Auto-update: ask on first open, then offer and install every newer release
- Vote for the next map at the end of a match
- Death screen parity with Krunker: layout, skins, player cards, art, blur and shadows
- Settings apply instantly; fields keep their text; sliders follow Krunker's steps
- Image hitmarkers
- Show Movement Speed with its settings
- Include the narrator countdown, ranked match-found and melee equip sounds in the download
- Cap long Nuke and siren sounds from mods
- Map objects: breakable triggers, every hosted model, destroy and respawn
- Sawed Off ammo is 2
- Log memory use every 30 seconds and after each map load

## Krodin v0.4.2-beta.1

A patch release on top of `v0.4.1-beta.1`. The first part is a summary, and the complete list follows.

### Maps

- **Lumber:** the missing pine trees are back, the stray "ghost" models are gone, and the invisible box that blocked one tree spot is now the tree's real trunk hitbox. The sky dome is drawn.
- **Eterno Simulator and Piazza:** surfaces that use Krunker's hosted textures now show them. Piazza's arches are drawn as open arches instead of solid disks, and objects that are invisible in Krunker are hidden.
- **Kanji:** launch pads and light cones are drawn.
- **Lush** and the other maps benefit from the same fixes: glowing surfaces, see-through materials, cylinders and sky domes.

The map files were already current. Krodin had been ignoring or misreading several of Krunker's map object properties. The download is a few MB larger because it now includes the hosted models and textures these maps use.

### Mods

- **Hit sounds that were silent now play.** Sound files edited with MP3Gain carry an extra tag that Krodin's decoder choked on (the idrc mod's hit sound).
- **Mod sounds in other formats now play.** Many mods rename AAC or Ogg Vorbis files to `.mp3`. Krodin now checks what each file really is, like the browser does. AAC uses the decoder built into Windows. A sound Krodin still cannot play is named in the log.

### HUD and end screen

- **Clan tags.** Players' clans show after their names on nametags, the top-right leaderboard, the Tab scoreboard and the end-of-match tables, in Krunker's format. Krunker's special clans are gold. In ranked, clans stay hidden until warmup ends, as in Krunker.
- **Escape on the end screen** now switches between the results and the menu as many times as you like.
- **New end titles.** Krunker's current Victory art, and its "ENDED" title for modes with no winner.
- **FPS counter.** It no longer stops at 4096 in small windows.

### Complete list of changes

- Use Krunker's current Victory art and add its Ended title
- Escape toggles between the end screen and the menu
- Map parity: hosted art, visibility, arches, sky domes, launch pads (Lumber, Piazza, Eterno Simulator, Lush, Kanji)
- Play mod sounds that end with an APE tag
- Play mod sounds that are Ogg Vorbis or AAC renamed to .mp3
- Show clan tags on nametags, leaderboard, scoreboard and end tables
- Count FPS above 4096

## Krodin v0.4.1-beta.1

A hotfix and feature update for `v0.4.0-beta.1`. The first part is a summary, and the complete list follows.

### Fixes

- **Missing HUD icons.** The K/D counter icons and the end screen's victory, defeat and draw titles were missing from the 0.4.0 installer and zip. They're back.
- **Account name after joining.** After switching lobbies you could stay `Guest_<number>` until your first death. Krunker often confirms your login just after you spawn and then renames you, and Krodin now applies that rename straight away.

### New

- **No login needed to join.** If you aren't logged in, joining any lobby from an invite link or the Servers page joins you as a guest. The "Play as guest" button is gone and the Servers page is open to everyone. Hosting a game still needs a Krunker account. A saved login that has expired is renewed instead of falling back to a guest.
- **Killstreaks.** Streak slot 1, 2 and 3 binds (keys 1, 2 and 3 by default) call in your earned streaks, as in Krunker. They're in Settings → Controls and import and export with your Krunker settings. Earned streaks show beside the ammo box, and the Nuke plays Krunker's siren, blast and white flash. For now slot 3 is always the Nuke and the boxes show the streak's name instead of its image. Krunker only gives Nukes to logged-in accounts.
- **End screen chat.** You can open chat and keep talking on the end screen.
- **Class icons on the end screen.** Each player's circle on the end-screen leaderboard shows the class they last played.

### Complete list of changes

- Include the K/D counter and end-screen title icons in packaged builds
- Chat on the end screen
- End-screen leaderboard: each player's last-played class icon
- Join as a guest when not logged in; remove the Play as guest button
- Killstreak call-ins: Streak slot binds, the streak holder and the Nuke
- Rename players from Krunker's name update instead of waiting for a respawn

## Krodin v0.4.0-beta.1

The fourth beta. The first part is a summary of what changed since `v0.3.0-beta.1`, and the complete list follows.

### Highlights

- **Windows installer.** `Krodin-Setup-0.4.0-beta.1.exe` installs Krodin for your user only, with no admin rights needed, and adds a Start menu shortcut. The zip is still available if you prefer it. The installer isn't code-signed yet, so Windows SmartScreen will warn you the first time.
- **Your data lives outside the game folder.** Settings, logs, the cache and mods now live in `%LOCALAPPDATA%\Krodin`, so updating or reinstalling no longer touches them. On first start, Krodin copies your old settings and mods from beside the exe. To keep the old layout, put an empty `portable.txt` file next to `Krodin.exe`. Settings → Gameplay → Diagnostics has an "Open logs folder" button.
- **Krunker HUD by default.** New installs start with the Krunker HUD style.
- **K/D counter.** Krunker's "Show K/D Counter" setting, off by default, which imports and exports with your Krunker settings. FPS and ping now look like Krunker's and sit beside the timer, and all Krunker-style HUD text uses the Krunker font.
- **Krunker customization.** Score popups, damage numbers, nametag styles, the throwing-knife crosshair, the progress bar and UI scale, all as in Krunker's settings.
- **Show sights.** A setting and a Toggle sights bind (unbound by default) that hide weapon sights, for custom models that break with them.
- **Asset pack.** Game files ship as one `assets.kpak` with compressed world textures. Adds Texture quality and Mip bias settings, and mod packs still work.

### Gameplay

- **Hardpoint rounds:**
  - Public Hardpoint is one round.
  - Comp and ranked Hardpoint use the lobby's rounds, 3 by default, played as best-of with No Draws.
  - A tied round gets 60 extra seconds.
  - The round counter only shows when there's more than one round.
- **Ramps:** shots pass through ramps as they do in Krunker. Bullet holes no longer float in the air above a slope, and tracers leave the barrel when you stand on one.
- **Bullet holes:** they now appear on every map object a shot hits, as in Krunker.
- **Slide timer:** it counts in double-precision milliseconds, like Krunker.
- **Net rate:** the 720 and 1000 Hz options are gone, so 520 Hz is the top. A saved rate above 520 loads as 520.

### Settings

- **Krunker settings import and export:** these now cover the per-weapon viewmodel and more keybinds, and importing then exporting keeps every setting unchanged.
- **Audio:** Krunker's HRTF and distance falloff only, with Krunker's volume sliders and sound volumes. The old spatial audio, falloff and loudness options are gone.
- **Cursor:** the Play click that enters or re-enters the game now captures the cursor straight away.

### Complete list of changes

- Keep user data outside the install folder; Windows installer
- Default the HUD style to Krunker
- Capture the cursor on the Play click that (re)enters the game
- Bullet holes on every hit map object, as in Krunker
- Krunker settings parity: per-weapon viewmodel, more keys, lossless round trip
- Slide timer in double-precision milliseconds, like Krunker
- Match Krunker's audio: HRTF and Krunker falloff only, Krunker's sliders and sound volumes
- Asset pack (assets.kpak) with compressed world textures, Texture quality and Mip bias
- Krunker customization: score popups, damage numbers, nametags, throwing crosshair, progress bar, UI scale
- Remove the 720 and 1000 Hz Net rate options; 520 Hz is the top
- Show sights setting and Toggle sights bind
- K/D counter, Krunker-style FPS and ping, and the Krunker font across the Krunker HUD
- Hardpoint: one round in public lobbies, the lobby's rounds in comp and ranked
- Shots pass through ramps, as in Krunker
- Internal: test builds compile with 4 threads

## Krodin v0.3.0-beta.1

The third beta. The first part is a summary of what changed since `v0.2.0-beta.1`, and the complete list follows.

### Highlights

- **Host comp lobbies.** The Host page creates a Krunker custom game with the Competitive preset and gives you the invite link. Hosting and the Servers page need a Krunker account login.
- **Krunker-style comp menu.** Competitive and ranked lobbies now use a copy of Krunker's comp lobby screen: the class bar, the team scores and lists, the timer and Krunker's button row, plus Servers and Mods buttons. One click picks a class, using that class's last secondary (the pistol the first time). The brush button opens the loadout.
- **Melee skins (local only).** The loadout page's Melee section opens a picker of Krunker's melee skins. The skin you pick shows in first person, in its own inspect style and sounds, in the HUD, the killfeed and your shadow. It is cosmetic and only on your screen: nothing is sent to Krunker, and other players see your real skin.
- **Quality presets.** Settings → Video → Quality preset: Potato, Low, Medium or High. Potato is for weak laptops and integrated GPUs.
- **Render distance.** Krunker's Render Distance setting, which also imports and exports with Krunker settings.
- **Fixed leaderboards.** Scores and kills now update in every Krunker mode, including Zombies.
- **New name and icon.** The game is now `Krodin.exe`, with the Krodin logo as its icon, and the download no longer has "Testing" in its name. If you pinned `krodin_client.exe` to the taskbar, or picked a GPU for it in Windows or the NVIDIA Control Panel, do that again for `Krodin.exe`. Thanks to @ylive-wav (`@_ylive` on Discord) for the logo.

### Joining and hosting

- **Hosting:** creates the lobby on the same connection, solves Krunker's lobby check by itself, and stops with a clear message if Krunker's verification window is signed in to a different account or as a guest.
- **Regions:** joins and hosting now send the lobby's own region (or the one you chose), which fixes joins that were sent to the wrong region and asked for a verification they didn't need.
- **Join errors:** a failed join shows Krunker's reason in plain words, for example "Couldn't join: That lobby is full", instead of the raw server reply.

### Menus and settings

- **Comp lobby screen:**
  - Full classes are greyed out with a lock, and so is your own class.
  - Enemy classes show as "???".
  - "Waiting for players" shows above the button row.
  - Icons use Material Icons, the same icon font Krunker uses.
  - The orange focus ring only shows when you use the keyboard (Tab or arrows), never after a click.
- **Melee picker:** searchable, with a preview for each skin. Animated skins are not included yet.
- **Render scale warning:** setting Render scale above 100% shows a 5-second notice, because it costs a lot of FPS.

### Graphics and performance

- **Vulkan fallback notice:** if Vulkan can't start, Krodin uses OpenGL as before, and now tells you why (no driver, a GPU that only has an older Vulkan, missing features). A driver update may fix it, and Krodin tries Vulkan again on every start.
- **Smoother mouse input:** the cursor is pinned while you play, so moving the mouse no longer causes slow frames. Aiming is unchanged.
- **Smaller download:** Krunker's configs and the bundled maps ship as compact binary packs.

### Diagnostics

- The log records why Vulkan couldn't start, and failed joins log Krunker's full reply.

### Complete list of changes

- Ship Krunker configs and bundled maps as compact binary packs
- Warn when Render scale is above 100%
- Leaderboard: stats for every Krunker mode
- Pin the cursor while playing so event polls stay cheap
- Tell the player when Vulkan can't start (OpenGL fallback notice)
- Leaderboard: Zombies sends points, zombies, downs and damage
- Quality presets (Potato, Low, Medium, High) and Krunker's Render Distance
- Join errors: show Krunker's message, not the HTTP payload
- Krunker-style comp/ranked lobby menu and local melee skins
- Host Krunker custom games (Competitive preset); Servers and Host need a login
- Name the Windows client Krodin.exe and give it the Krodin logo icon
- Internal: hold the embedded config pack through a pointer, opt-in Tracy profiler instrumentation, and a log analyser for tester logs

## Krodin v0.2.0-beta.1

The second beta. The first part is a summary of what changed since `v0.1.0-beta.1`, and the complete list follows.

### Highlights

- **Server browser.** A new Servers page lists Krunker's public lobbies, with filters, sorting and a ping for each region. Click a lobby to join it. Only lobbies on maps Krodin can load are listed.
- **Mod explorer.** A new Mods page searches Krunker's public mod packs, shows their thumbnails, and installs them. A pack's textures and sounds apply in game without a restart.
- **NVIDIA Reflex.** Settings → Video → NVIDIA Reflex: Off, On, or On + Boost. It works on NVIDIA GPUs with the Vulkan renderer.
- **Render scale.** This is Krunker's "Resolution" setting. It draws the 3D world at fewer pixels while the HUD and menus stay sharp, which helps low-end PCs and laptops.
- **Throwing knife.** The throwing-knife crosshair, plus a charge bar shared by the knife, the Infiltrator's Charge Rifle and the Crossbow. A thrown knife now leaves your hands, flies, and sticks into walls.
- **Kill sounds.** Krunker's headshot kill sound, and the kill sounds of weapon skins.
- **Chat killfeed.** Krunker's "Use Classic io Scoreboard" setting puts kill lines in the chat box instead of the top-right killfeed. In the Krunker HUD style, the chat now looks like Krunker's own chat box.
- **Spawn fixes.** You face the right way on spawn, and a stray shot on spawn is fixed.

### Gameplay and Krunker parity

- **Spawn direction:** on spawn and respawn you face the direction the server gives, instead of a random one.
- **Stray shot on spawn:** held mouse buttons are reset on spawn the way Krunker's `resetKeys` does it. You no longer fire a stray bullet when you spawn.
- **Overlapping players:** players are hidden while your camera is inside them, as in Krunker.
- **Throwing knife**:
  - Krunker's throwing crosshair while a throwable knife is held and fully aimed.
  - One charge bar for the knife throw, the Charge Rifle and the Crossbow.
  - The thrown knife leaves your hands, flies with Krunker's speed, gravity and spin, and sticks into walls.
- **Kill sounds:** `headshot_0` plays on your headshot kills, in live lobbies, Local Practice and Krodin servers. Weapon skins with their own kill sound play it in live lobbies. As in Krunker, a plain kill without such a skin is silent.
- **FFA HUD:** team scores and round wins are hidden in free-for-all modes, in both HUD styles.
- **Chat killfeed:** Settings → HUD → Killfeed → "Use Classic io Scoreboard".
  - Kill lines go to the chat box, and the top-right killfeed is hidden. Each line shows the killer, the weapon picture, wallbang and headshot badges, and the victim.
  - Lines follow the chat's timer, height, opacity, background opacity and text outline settings. The setting imports and exports with Krunker's `oldScoreboard` key.
  - In the Krunker HUD style, the whole chat uses Krunker's chat box. That means one dark box at the bottom left, Krunker's font, and Krunker's input row with a Team / All label.

### Menus and settings

- **Servers page**: Krunker's public lobbies with filters, sorting, a ping for each region, and joining through the invite path.
  - Lobbies on custom maps, or on maps Krodin has no data for, are hidden.
- **Mods page**: search, thumbnails, download and install. A pack's textures and sounds apply in game without a restart.
- **Key binds:**
  - New **Primary weapon** (T) and **Toggle weapon visibility** (unbound) binds, matching Krunker's.
  - Each key bind has a **Reset** button that restores that one bind to its default.
  - Importing Krunker settings warns you when Fire or Aim ends up unbound. Krunker's export leaves out binds still at their defaults, so an import can clear them.
- **Render scale** (Krunker's "Resolution"), for both OpenGL and Vulkan.
- **Motion blur** with a strength slider. This is Krodin's own setting and is off by default.

### Graphics and performance

- **NVIDIA Reflex** (Vulkan): Off (default), On, or On + Boost.
- **Intel UHD and minimised-window hangs fixed:** OpenGL never waits forever on GPU frame fences or timer queries. Rendering pauses while the window is minimised, which also fixes the GPU resets some players hit.
- **Fonts:** the font fallback searches more fonts and handles emoji sequences. Characters that still can't be drawn are logged, so they can be fixed.

### Diagnostics

- The log records the build version and commit at startup and on every join, so a log always says which build wrote it.

### Complete list of changes

- Log the build version and commit at startup and on every join
- Add Primary weapon and Toggle weapon visibility binds
- Add an in-game server browser for Krunker's public lobbies
- Mod explorer: search, install and apply Krunker mod packs
- Log missing glyphs, widen the font fallback, handle emoji sequences
- Motion blur with a strength slider (Krodin's own, default off)
- Never block forever on GL frame fences and timer queries (Intel UHD 620 hang)
- Server browser: list only lobbies on maps Krodin can load
- Hide team scores and round wins in FFA HUDs
- Render scale (Krunker's Resolution setting)
- Warn when a settings import leaves Fire or Aim unbound
- Add a Reset button to each key bind
- Add NVIDIA Reflex low-latency mode (Vulkan)
- Hide players the camera is inside (Krunker back-face culling parity)
- Fix stray shot on spawn: reset held mouse buttons like Krunker's resetKeys
- Face the server's spawn direction on (re)spawn
- Throwing-knife crosshair and weapon charge bar (knife, Charge Rifle, Crossbow)
- Play Krunker's headshot kill sound on local kills
- Add Krunker's chat killfeed (Use Classic io Scoreboard)

## Krodin v0.1.0-beta.1

The first beta. Download it from the Releases page.
