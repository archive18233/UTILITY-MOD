GT Toolkit
A client-side quality-of-life mod for Gorilla Tag (PC VR), built as a single BepInEx plugin.
Time of day, nametags, a cinematic camera, tag/PSA detectors, game sense, a lobby hopper,
color changer and performance settings, all controlled from an in-headset menu.
> Everything runs on **your** client. Visual changes (time, brightness, nametags, camera)
> are only seen by you. The one exception is **Color**, which changes your gorilla's color
> through the game's own color system, exactly like the in-game color screen.
---
Requirements
Gorilla Tag (Steam, PC VR)
BepInEx 5.4.x (x64, Mono) installed in the Gorilla Tag folder
Install
Install BepInEx 5 and run the game once so it creates `BepInEx\plugins`.
Copy `WeatherTimeChanger.dll` into:
```
   C:\Program Files (x86)\Steam\steamapps\common\Gorilla Tag\BepInEx\plugins\
   ```
Launch the game. The log (`BepInEx\LogOutput.log`) shows `Time Changer ... loaded`.
To update, close the game, replace the DLL and relaunch. Plugins only load at startup.
---
Controls
Action	How
Open / close VR menu	Y (left controller, upper button)
Press a VR menu button	Poke it with your right index fingertip
Open / close desktop menu	Tab, Right Ctrl, Insert, or the Menu button top-left
Grab the camera rig	Right grip near it, let go to leave it standing
The VR menu appears in front of you and stays where it spawned. Pressing Y again
shatters it closed. Press Y twice to bring it back in front of you.
The desktop menu has 8 tabs: Time, Nametags, Overlay, Lobby, Color, Camera, Alerts, Perf.
---
Features
Time
Night / Morning / Day / Evening presets that switch the game's real skies.
< Sky > steps through all 10 of the game's sky slots.
Reset time returns control to the game's normal clock.
Works through the game's own day/night manager, locally.
PC brightness
Darker / brighter from −2 to +2 stops.
Affects your PC monitor only; the headset view is untouched.
Overlay
FPS and ping box in the top-right of the PC screen (each toggleable).
VR menu size slider (0.4×–1.3×; reopen the menu to apply).
Nametags
Floating tags above other players. They hide when a wall is between you and
that player, so they never show through walls.
Show / hide: name, platform (PC/Quest), player FPS, color code
(0–9 per channel with a color swatch).
Look: size, height, opacity, same size at any distance.
Font picker using fonts installed on your PC, plus Bold.
Color
R / G / B bars from 0–9, the same scale as the in-game color screen.
Really changes your color: saved, applied and visible to the room.
Lobby hopper
Joins public rooms until one has at least your minimum players.
Settings: min players (1–10), delay between hops (6–30 s), max hops (5–50).
Controllers buzz when a room is found.
Join a room normally once first, since it uses the game's last join trigger.
Camera mod: TC Cam Wide
A spawnable cinematic camera rig for recording and streaming.
What it films is shown on your PC screen only, never in the headset.
Modes: First person, Third person, Handheld (view from the rig).
Smoothing presets: Off, Light, Smooth, Cinematic, Ultra, plus separate
Move and Turn smoothing.
FOV, third-person distance, roll lock (level horizon).
Speed effects: FOV widens with speed, speed lines, live m/s readout.
Viewfinder screen on the rig, cinema bars (2.39:1).
Performance: resolution 50–100 %, camera FPS cap (30 / 45 / 60 / max),
anti-aliasing on/off.
Tag detector
When you get tagged: sound, buzz and a pop-up showing who tagged you and how far.
Distance unit: 1 ft = 1 gorilla length (or real metres).
Lag-compensated: lines the tagger's hand up with where your body was one
network delay earlier, so normal tags read near 0.
Tagger identity comes from the game's own tag record when available.
Grades: clean (≤ 1 ft), a reach (≤ 2.5 ft), LONG (> 2.5 ft).
No false alert when a new round simply makes you "it".
Log of your last 5 tags and a Test pop-up button.
PSA detector (possible playspace abuse)
Flags players who seem to walk, crouch or jump in real life instead of moving
with their arms. It judges from head and hand movement patterns, so treat alerts
as "worth a look", not proof.
If someone tags you right after a PSA move, the tag pop-up mentions it.
Settings: each move type on/off, sensitivity (Low / Normal / High), Only on tags.
Game sense
A status line in the headset and/or on the PC:
Survivor: distance to the closest lava, how many lava are "on you".
Lava: distance to the closest survivor, how many are in reach.
Round totals: lava vs. survivors left.
Danger beep when visible lava gets within ~2.5 m.
Adjustable "on you" range (2–12 m).
Only counts players you can actually see (no wall info).
Performance
MAX FPS preset / Default look one-tap buttons.
Texture quality for all textures: Full / Half / Quarter / Eighth.
Headset resolution: 100 / 90 / 80 / 70 %.
No anti-aliasing, No shadows, Low LOD.
Lite VR menu (default on): skips the menu's per-frame effects.
Low-detail textures per category: Fur, Lava monkey, Walls, Ground, Branches
(renders that category at ¼ resolution; turning it off restores the originals).
Saved settings are re-applied about 6 seconds after launch.
> The low-detail options lower the resolution of the game's current textures.
> They do not restore old textures from earlier versions of the game.
---
Configuration
All settings save automatically to:
```
BepInEx\config\com.kindmops.weathertime.cfg
```
Sections: `Brightness`, `Overlay`, `Nametags`, `Lobby`, `Camera`, `TagDetector`,
`PSA`, `GameSense`, `Performance`. Delete the file to reset everything.
---
Troubleshooting
Problem	Try
Nothing happens at all	Check `BepInEx\LogOutput.log` for the `Time Changer` line
VR menu won't open	Use Show VR menu at the top of the desktop menu
Stutter / bounciness	Performance → MAX FPS preset, keep Lite menu on, despawn the camera
Camera costs too much FPS	Camera → resolution 60 %, FPS cap 30, anti-aliasing off
Tag distances look off	Tell the dev; each tag writes a `[TAG]` line with ping and timing to the log
A low-detail category does nothing	The Perf tab shows how many materials each category found
---
Fair play
Nametags and game sense only use players you can see; nothing shows through walls.
The tag and PSA detectors only report after something happens.
Nothing here changes your movement, reach, speed or other players' games.
Use mods responsibly and follow Gorilla Tag's rules for public lobbies.
---
Building from source
The plugin is plain C# (`net472`, Mono). Reference these from your game install
(`Gorilla Tag_Data\Managed`) and `BepInEx\core`:
`BepInEx`, `netstandard`, `UnityEngine`, `UnityEngine.CoreModule`, `UnityEngine.IMGUIModule`,
`UnityEngine.TextRenderingModule`, `UnityEngine.XRModule`, `UnityEngine.VRModule`,
`UnityEngine.PhysicsModule`, `UnityEngine.AudioModule`, `Unity.RenderPipelines.Core.Runtime`,
`Unity.RenderPipelines.Universal.Runtime`, `Unity.RenderPipelines.GPUDriven.Runtime`
Source files: `Plugin.cs`, `VRMenu.cs`, `NametagController.cs`, `GameApi.cs`, `LobbyHopper.cs`,
`CameraMod.cs`, `ScreenFX.cs`, `TagDetector.cs`, `PsaDetector.cs`, `GameSense.cs`, `Perf.cs`.
---
Made by kindmops.
