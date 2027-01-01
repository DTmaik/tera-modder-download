# Tera Modder

Tera Modder runs mods for TERA, the ones you know from Tera Toolbox. It's one program for Patch 31, 33, 46, 100, 115 and
Phoenix.

**[Download Tera Modder](https://github.com/DTmaik/tera-modder-download/releases/latest/download/TeraModder.zip)** (Windows, about 50 MB, [what's new](https://github.com/DTmaik/tera-modder-download/releases/latest))

## Video

https://github.com/user-attachments/assets/df929d5f-4fed-4f16-8b09-6f0e88bab908

The video starts muted, so turn the sound on in the player. It's also [on YouTube](https://www.youtube.com/watch?v=XfVY5w2Oqwg) in full quality.

## The program

![Tera Modder's Home page with the starter pack for P31](docs/images/home.jpg)

## What it does

If you play on different patches, you usually end up with one Toolbox for each of them. Here they share one program, and
every patch still has its own mods and its own log. You can also have several games open at once, say P31 next to P115 or
two clients of the same patch. Each game gets its own copy of the mods.

You can switch a mod on or off, reload it or install a new one in the middle of playing. It works at once, so there's no
need to restart the game or log in again.

P31, P33, P46, P100 and P115 need no setup: Tera Modder finds your game and knows which patch it is. If you don't know
which mods to take, choose your patch and press one button, and you get a good selection to start with.

`!tera ui` opens a small window over the game where you change the settings of your mods. Almost 90 mods that only had chat
commands (or an old menu) got a settings window of their own, and the menus of the other mods open in the same look.

It also needs less processor time than Tera Toolbox and stays quicker when a lot is going on.

### Compared with Tera Toolbox

| | Tera Toolbox | Tera Modder |
|---|---|---|
| Patches | one Toolbox for each patch | all in one program |
| Two patches at the same time | no, the second Toolbox says that one is already running | yes |
| Switch a mod on or off in the window | counts from the next start | works at once, in every open game of that patch |
| Reload a mod while playing | chat command, if the mod allows it | one click, except for the two core mods |
| Install a mod while playing | counts from the next start | works at once |
| Processor use with 49 mods * | 8.9 % of one core | 5.4 % |
| Slowest 1 % of the packets when a lot is going on * | 1.08 ms | 0.81 ms |
| Mod updates | the server's certificate is not checked | it is checked (you can switch that off) |
| Mods that change game files (GPK) | yes | yes, but not on Phoenix |

\* Measured on 21 December 2026 with 49 real P31 mods and a simulated game. In quiet moments both are equally fast, and
neither makes your ping lower.

## Getting started

1. [Download the zip](https://github.com/DTmaik/tera-modder-download/releases/latest/download/TeraModder.zip) and unpack all of it into a folder of your own, for example `C:\Games\TeraModder`. It has
   everything in it.
2. Open `TeraModder.exe`, choose your patch and press **Install**.
3. Start TERA as always and log in. When all three steps on Home have a check mark, your mods are on.

Then type `!tera ui` in the game's chat to see them.

Windows may warn about an unknown publisher, because the program has no paid certificate. Click **More info**, then
**Run anyway**.

If you already use a Tera Toolbox, press **I have a Tera Toolbox: take over its mods** on Home, or **Import from Toolbox**
under My Mods. This copies your mods and their settings and leaves the Toolbox as it is. Just don't run both for the same
game.

## Which TERA works?

| Patch | What you have to do | Tried in the real game |
|---|---|---|
| P31 | nothing | yes, on OSTO |
| P115 (OSTO) | nothing | yes |
| Phoenix | once: press **Set up** when Tera Modder asks | yes |
| P46 | nothing | not yet (made for Play Tera) |
| P33 | nothing | not yet |
| P100 (other servers) | nothing | yes, on one server |

Tera Modder finds Phoenix on your computer and asks if you want to use your mods there. If it doesn't ask, start Phoenix
while Tera Modder is open, or choose Phoenix on Home. Phoenix uses the P100 mods, so you find them under P100.

If Tera Modder doesn't react to your game, you can enter its server by hand. The
[technical guide](docs/TECHNICAL.md#getting-the-games-traffic-to-tera-modder) says how.

## The window

Home shows whether everything is ready and what to do next. If something is in the way, it tells you and has a button for
it. In the Log you see what Tera Modder and your mods are doing. Every patch has its own tab there, with a count of errors
and warnings.

Under My Mods you switch mods on and off, reload or delete them, open their windows and choose whether they update
themselves. Get More Mods is for finding new ones, and whatever a mod needs is installed with it. The GitHub symbol next
to a mod opens its page. In the Settings you can change the language (English or German), the colors, what happens at
the start, ExitLag and your own game servers.

## In the game

<img src="docs/images/tera-ui.png" alt="The window that tera ui opens over the game" width="300"> <img src="docs/images/mod-window.png" alt="The settings window of FPS Utils" width="380">

You can type these in any chat. In the TeraModder channel (`/8`) they also work without the `!`.

| Command | What it does |
|---|---|
| `!tera ui` | opens the window with your mods, their settings and switches |
| `!tera ui <mod>` | opens the window of one mod |
| `!tera load <mod>` | starts a mod, also one you just copied into the folder |
| `!tera unload <mod>` | stops a mod |
| `!tera reload <mod>` | loads a mod again |
| `!tera list` | lists the mods that run |

The pin at the top of a window keeps it above the game. That only works if the game runs in a window or borderless, not in
exclusive fullscreen. With two games open, each one has its own windows, with the character's name in the title.

## Mods

You get mods from the starter pack on Home or from Get More Mods. If you have some of your own, put their folder into the
one of your patch, for example `mods\p31` or `mods\p115`. You can do that while you play: a moment later they are in
`!tera ui` and under My Mods as not loaded, and **Load** starts them.

Some mods are compiled and only run in Tera Toolbox's own engine. Tera Modder notices that and runs the mods of that patch
in the same engine, which it downloads once (78 MB) when the first such mod is loaded. You can switch this off in Settings.

GPK files (changed interface, models or sounds) work on every patch except Phoenix. Put them into the folder of your
patch (`gpk\p31`, `gpk\p33`, `gpk\p46`, `gpk\p100` or `gpk\p115`), then start the game. Settings has a button that opens the folder. The game's own files stay as
they are, and nothing is left in its folder afterwards.

Mods update themselves when Tera Modder starts, and you can turn that off for each mod. When there is a new Tera Modder,
Home says so: close TERA and press **Update**.

Shinra Meter is a big download, 331 MB for P31 and P115 and about 95 MB for P33 and P46. It opens when the game starts, so
if you install it while playing, start the game once more.

## If something doesn't work

Home usually says what is wrong and has a button for it. If it doesn't, look here:

| Problem | What helps |
|---|---|
| Home stays at "Log in" although you are playing | Tera Modder has to be open before the game. Close the game and start it again. |
| "Another Tera Modder is already running" | Only one can run at a time. Close the other one, then press **Try again**. |
| "Tera Toolbox is running too" | Both want the same game. Close the Toolbox. |
| Windows asks for administrator rights | This happens with game servers you entered yourself, or if the game itself runs as administrator. |
| `!tera ui` does something, but you see no window | Switch the game from fullscreen to windowed or borderless. |
| Shinra Meter doesn't open | Start the game once more. |
| Tera Modder's window turns black or closes and comes back | An overlay such as RivaTuner is in the way. Add `msedgewebview2.exe` there with detection level "None". Your mods keep running. |
| The game doesn't start any more with GPK files | One of them doesn't fit your game. Take it out of the `gpk` folder, or switch off **GPK mods** in Settings. |
| A mod causes trouble | Switch it off under My Mods. The tab of your patch in the Log shows its errors. |

If you're still stuck, press **Save log** in the Log tab and send the file along with your question.

## Good to know

- Your server decides whether mods are allowed. Ask there if you aren't sure.
- Mods are programs by other people and run with your rights, so only install what you trust.
- Tera Modder loads the same DLL into the game as Tera Toolbox does (P31, P33, P46, P100 and OSTO P115, but not Phoenix).
  Protected clients that encrypt their connection in their own way are not supported.
- Your settings are in `tera-modder.json`, your mods in `mods` and your GPK files in `gpk`. An update doesn't touch them,
  and it also keeps packet definitions you added or changed yourself in `data`. If you unpack a new version by hand, copy
  all of this into its folder.

## For developers

How it works, the settings file, the command line and writing mods: [docs/TECHNICAL.md](docs/TECHNICAL.md). The source
code isn't here, this page is only for the download.

## Thanks

Thanks to the makers of Tera Toolbox and of all the mods, to OSTO for the P115 core mods, and to neowutran, Gl0, Foglio
and others for Shinra Meter. These parts are used with permission or under their licenses. WinDivert is by basil00.

The idea for the Phoenix support came from Noctenium Elixir by AnEmanator.
