# Tera Modder: technical guide

How Tera Modder works, its settings file, its command line, and how to build and extend it. To play you don't need
any of this: see the [README](../README.md).

Tera Modder is a Rust rewrite of Tera Toolbox's proxy core. It sits between the game and the game server (or behind
Noctenium on Phoenix), decrypts the traffic, runs mods on it and encrypts it again. Tera Toolbox's JavaScript mods run
in a Node.js process of their own (the mod host); mods can also be written in Rust. The audit of the original toolboxes
and the design are in `docs/PLAN.md` in the repository.

**Contents:** [Build](#build) · [Command line](#command-line) · [The window](#the-window) ·
[The game's traffic](#getting-the-games-traffic-to-tera-modder) · [Settings file](#configuration-tera-modderjson) ·
[JavaScript mods](#javascript-mods-tera-toolbox-mods) · [Rust mods](#writing-a-mod-in-rust) · [Tests](#tests)

## Build

```powershell
cargo build --release
```

This builds two programs in `target\release`:

- `TeraModder.exe`: the window (Home, Log, My Mods, Get More Mods, Settings, Start/Stop), for playing.
- `tera-modder.exe`: the command line, for setup and tools (`import-data`, `import-mods`, `dc-extract`, …).

Both run the same engine with the same `tera-modder.json`.

The download for players is built with `node tools/package.js` (`dist\TeraModder-<version>.zip`: the two programs, the
README and this guide, `data`, `modhost`, `noctenium`, the client-interface DLLs, WinDivert and Node.js with its license,
nothing else). It builds the programs itself, so that no folder names of your computer end up in them, as they do with a
plain `cargo build --release`. `--extra <folder>` adds files of your own to it, which updates leave alone. Both programs
have the Visual C++ runtime built in, because not every Windows has it.

## Command line

```powershell
tera-modder init                 # writes tera-modder.json
tera-modder check                # what protocol versions are available, per patch
tera-modder run                  # start (default command)
```

The protocol data (`data/<profile>`: definitions, opcode maps, and the DataCenter pack for JavaScript
mods) ships with Tera Modder.

The config is `tera-modder.json` in the current folder, else next to the executable or in a folder above
it (so `target\release\tera-modder.exe` finds the project's config); `--config` overrides this.

To update a profile's protocol data from a Toolbox install:
`tera-modder import-data --profile p100 --from "<toolbox folder>"`. Profiles: `p31`, `p33`, `p46`, `p100`, `p115`, `phoenix`.

Each connection picks its patch on its own. The proxy works out the key schedule from the first encrypted
client packet, then reads the protocol version from `C_CHECK_VERSION` and loads the matching data.
You don't configure the patch per server.

## The window

- **One at a time:** opening `TeraModder.exe` again shows the window that is open already. A second copy in another folder
  says that the ports are taken, and by which program.
- **Autostart** is on for new settings files; in one from before 2026-12-25 it stays as it was.
- **Administrator rights** are asked for only when something needs them: game servers of your own (WinDivert), or a game that
  itself runs as administrator. As Tera
  Modder has to start again for it, it never asks by itself while someone plays: Home offers it then.
- **Mods** on or off and their updates are written to the mod's `module.config.json`, as Tera Toolbox does.
- **Log:** the tabs split it by patch. A saved log and `logs/tera-modder.log` always have the technical details
  (connections, ports, protocol data) that Settings → "Show technical details in log (debug)" adds to the window.
- **WebView2** draws the windows; it comes with Windows 10 and 11 and is a program of its own. Overlays that hook into every
  program (RivaTuner Statistics Server, for example) can make it crash. Tera Modder then opens its windows again within a
  second or two; the mods and the game go on.

### Updates of Tera Modder

When the window opens, and every 12 hours, it asks GitHub for the latest release (`modhost/release.json` says where) and
shows a newer one on Home. `gui.checkVersion: false` (Settings → "Tell me about new versions") switches that off. Nothing
is installed before **Update** is pressed, and not while a game runs. Then:

1. The zip named by `asset` in `release.json` is downloaded into `.update-<version>` and compared with the SHA-256 GitHub
   gives for it. Certificates are always checked here, whatever `jsMods.checkCertificates` says.
2. It is unpacked, and every file is compared with `modhost/files.json`, the list of files each release has.
3. Tera Modder stops. Files that are different are exchanged, files that are no longer part of it are removed unless they
   were changed. Everything else in the folder stays: `mods`, `gpk`, `logs`, `tera-modder.json`, files you added. In `data`
   nothing is ever removed, and definitions you added or changed stay as they are, even if the release has a file of the
   same name (the log names those). If something fails, all files go back to where they were.
4. The new `TeraModder.exe` starts and removes what is left of the old version.

Without `asset`, or in a folder without `files.json`, the button opens the download page instead. For a release: raise the
version in `Cargo.toml` and `tauri.conf.json`, run `tools/package.js`, upload the zip under the name in `asset`, with the
tag `v<version>`. `node tools/self-update-test.js` tests all this with made-up releases.

## Getting the game's traffic to Tera Modder

**Without setting anything up** (as Tera Toolbox), Tera Modder watches for TERA clients (`TERA.exe`, OSTO
115's `TERA.osto.exe`) in any folder and reads the patch from the client's `Binaries\ReleaseRevision.txt`:

- **P31, P33, P46, P100 and OSTO P115** get Tera Toolbox's client-interface DLL (shipped in `client-interface/`, the
  32-bit one for P31, P33 and P46, the 64-bit one for P100 (92 and 100) and `TERA.osto.exe`). The game hands its server list to Tera Modder, which
  points each server at a local proxy: the game connects through Tera Modder, with the server's name and id
  (Shinra Meter) taken from the list. No server address, no game path, no WinDivert. With ExitLag and
  `divert.chain.upstreamAs` set, Tera Modder's own connection goes through ExitLag, as Toolbox's does.
- **Protected clients**, which encrypt the connection in a way of their own, are not supported. Tera Modder leaves the one
  it knows alone, also when it is set up below.
- **Phoenix** (a P100 client with `noctenium.exe` next to the game program) comes through the Noctenium bridge, see below.
- Other clients are left alone.

For other servers and launchers, these ways can be set up:

| Patch | How |
|---|---|
| P115 without the DLL | Client-interface server on `127.0.0.10:39740` (on by default). The OSTO launcher's **shim mode** speaks this protocol and sends the server list; Tera Modder rewrites it to loopback proxies. Run `tera-modder osto link` once so the launcher connects to that port (see below). *Untested with the real launcher.* |
| P100, P31 without the DLL | **SLS proxy**: Tera Modder fetches the server list, points every server at a local proxy and serves the result. Point the launcher's server-list URL at it, or add a hosts entry for the SLS host name and set `upstreamIp`. Or use **fixed redirects** if you can edit the server list yourself. |
| Any launcher whose server list can't be rewritten | **WinDivert redirection**: connections to the configured game servers are redirected to Tera Modder with the WinDivert packet driver. Needs administrator rights. See below. |
| Phoenix | **Noctenium bridge** on `127.0.0.1:39741`: no redirect at all. Noctenium hands over the decrypted packets. See below. |

`tera-modder.json` examples:

```json
"sls": [
  { "listen": "127.0.0.1:39742", "upstream": "http://sls.example.com/servers/list.en", "upstreamIp": "203.0.113.5", "profile": "p100" }
],
"redirects": [
  { "name": "My server", "listen": "127.0.0.20:7801", "target": "203.0.113.5:7801", "profile": "p31" }
]
```

`upstream` may also be a local file path (a saved server list). `tera-modder sls-preview <url>` shows what a list contains.

### Ports

Tera Modder doesn't use the old toolboxes' ports, so it doesn't clash with them:

| What | Old toolboxes | Tera Modder |
|---|---|---|
| Client interface | `127.0.0.10:9250` | `127.0.0.10:39740` |
| Noctenium bridge | `127.0.0.1:9260` | `127.0.0.1:39741` |
| SLS proxy (suggested) | none | `127.0.0.1:39742` |
| WinDivert redirection | none | `0.0.0.0:39745` (only accepts redirected connections) |
| WinDivert chain mode (ExitLag) | none | `127.0.0.1:39746` |
| Game proxies, one per server | `127.0.0.20:9250+` | `127.0.0.20:39750+` |

All of them can be changed in `tera-modder.json`. The game finds them on its own: the game proxies come from
the rewritten server list, and the bridge port is written into the settings of the script in the Phoenix game.

### WinDivert

OSTO P31 needs this only without the client-interface DLL (`clientInterface.injectDll` off), but it is a good example.
The OSTO P31 launcher (`OSTOLauncher.exe`) fetches the server list over HTTPS from an
address built into the launcher and hands it to the game itself. The list contains the server's IP
(`40.160.19.132:7801`), so neither the SLS proxy nor a hosts entry can change where the game connects.
Tera Modder uses [WinDivert](https://github.com/basil00/WinDivert) 2.2 instead: a signed packet-filter
driver that redirects the game's connection to that IP to Tera Modder, which then connects to the real
server itself. The game process is not touched.

1. `WinDivert.dll` and `WinDivert64.sys` belong into `windivert\` next to `tera-modder.json`. The download has them; when
   building it yourself take them from the `x64` folder of `WinDivert-2.2.2-A.zip`.
2. Configure the servers:

   ```json
   "divert": {
     "enabled": true,
     "dir": "windivert",
     "listenPort": 39745,
     "targets": [ { "name": "OSTO P31", "address": "40.160.19.132:7801", "profile": "p31" } ]
   }
   ```

3. Open PowerShell **as administrator** in the Tera Modder folder and check the setup. `--live` makes one
   test connection to the server through the redirection and closes it again:

   ```powershell
   .\target\release\tera-modder.exe divert check --live 40.160.19.132:7801
   ```

4. Start `tera-modder run` in that administrator PowerShell, then start the game from the launcher as usual.
   Don't start the launcher's own toolbox at the same time. Double-clicking `tera-modder.exe` works too:
   with servers in `divert.targets` it asks Windows for administrator rights and continues in a new window.

If Windows asks whether `tera-modder.exe` may accept connections, allow it: the redirected connection
arrives as an incoming connection. If it is blocked, Tera Modder logs a warning after a few seconds and
the game can't connect while redirection is on. Connections that were open before Tera Modder started are
left alone. When Tera Modder stops, the redirection stops with it.

With a **Game program** set, the mods of that patch start when the game starts, as with Toolbox: tools that
mods launch, such as Shinra Meter, are then running before the login. Without it they start with the first
server connection.

Several games can run at once, of the same patch or of different ones. Each connection gets its own mod
instances, and the client mods and client-interface DLL of the game program that made it, which Tera Modder
recognises by its process. A mod switched on or off reaches every running game of its patch. Mods with one
global part, such as Shinra Meter's link to the meter program, run it once per patch, from the patch's first game
to its last: when the meter is in two patches' mods folders and both are played at the same time, the first patch to
start gets it, as with two Toolboxes. After its last game ended the other one gets it, at its next login.
`cargo test --test multi_client` checks this with two P31 games and a P115 game
(`TM_MULTI_MODS=<mods folder>` adds copies of real mods).

Give each server its **Server ID** (as in the game's server list; OSTO is 10). With WinDivert Tera Modder
doesn't see the server list, and mods such as Shinra Meter identify the server by it. If it's missing,
Tera Modder takes it from the login and says in the log which number to enter.

### ExitLag

ExitLag routes by the name of the program that opens a connection. While it runs, Tera Modder's own connection to the
server is therefore opened by a helper process: a copy of `tera-modder.exe` in `windivert\route-as\` named like a program
ExitLag routes. ExitLag's "Tera Private" profile routes `Tera.exe` and `electron.exe` (tested with
`tera-modder net-probe`), so the helper runs as `electron.exe`. It only opens the connection and hands the socket over to
Tera Modder, so the packets don't take a detour:

```json
"chain": { "enabled": true, "listenPort": 39746, "via": ["ExitLag.exe"], "upstreamAs": "electron.exe" }
```

For the games with the client-interface DLL that is all there is to it: no WinDivert, no administrator rights. When ExitLag
isn't running, the connection goes directly.

Servers redirected with WinDivert need more, as ExitLag also takes over the game's connection inside Windows, before
WinDivert can see it: the game ends up connected to ExitLag's local proxy (`127.0.0.1:<port>`). Chain mode (`divert.chain`, on
by default) handles this:

* When a game client connects to a port that `ExitLag.exe` listens on, Tera Modder takes that local
  connection over (WinDivert also sees loopback traffic). The game doesn't notice. A routed connection no
  longer shows which server it was for, so each target names its game client in `process`, and only that
  client is taken over. Other games ExitLag routes (Phoenix's `TERA.exe`, for example) are left alone:

  ```json
  "targets": [ { "name": "OSTO P31", "address": "40.160.19.132:7801", "profile": "p31", "process": "C:\\Games\\OSTO\\Binaries\\Tera.exe" } ]
  ```

Game clients ExitLag doesn't route at all (OSTO 115's `TERA.osto.exe`) are redirected the normal way. With
`"viaRoutingTool": true` on a target, Tera Modder still opens its own connection to that server through the
helper, so ExitLag routes it anyway. When ExitLag isn't running, that connection simply goes directly.

With ExitLag off, the normal WinDivert redirection takes over again; nothing needs to be switched.
The log says which way a connection went (`taken over from ExitLag.exe` or `redirected`).

### OSTO 115 without the DLL

The OSTO launcher's shim reads the client-interface address from `config.json` in the toolbox folder it is
set to (keys `interface_listenip` / `interface_listenport`, default `127.0.0.10:9250`). Point it at Tera
Modder once:

```powershell
tera-modder osto link --toolbox "<OSTO folder>\toolbox"
```

`tera-modder osto unlink` removes the two keys again. The old OSTO toolbox would then listen on the
same port, so don't run both.

### Patch 33

Works like P31, for clients whose `ReleaseRevision.txt` says 33, such as the RU client (33.08). *Not yet tried with a real
client.*

Tera Modder uses the standard TERA encryption; servers that change it (keys taken from a
protected client) are not supported. JavaScript mods go in `mods/p33`.

### Patch 46

Works like P31, for clients whose `ReleaseRevision.txt` says 46, such as Play Tera's (46.05). The protocol data and the mod
list are those of the [Toolbox for Play Tera](https://github.com/tera-classic-toolbox/tera-toolbox-playtera), and so is the
DLL. There is no DataCenter pack for it: mods get their game data from the running game, through the DLL. JavaScript mods
go in `mods/p46`. *Not yet tried with a real client.*

### Patch 100

Works like P115, for 64-bit clients named `TERA.exe` whose `ReleaseRevision.txt` says 92 or 100. JavaScript mods go in
`mods/p100`, the folder Phoenix uses too.

### Phoenix

Phoenix holds its connection to the server in a program of its own, Noctenium. A script of ours runs in it, the
Phoenix Bridge (`noctenium/phoenix-bridge.js`), and asks Tera Modder about the packets that mods want to see. On every
start Tera Modder puts the script into the game's `Binaries\noctenium\` folder and an entry for it into
`Binaries\bunfig.toml`; other `preload` entries there stay, except the bridge of another toolbox. No other toolbox is
needed.

The game has to be set up once. Tera Modder finds its folder in Windows' list of installed programs (`InstallLocation`
of the launcher), or by the running game, and the window asks before it writes anything there. It asks at most once when
it finds the game and once more when the game runs (`gui.phoenixLater`); after that, Home offers "Set up" while the game
runs. Choosing Phoenix on Home asks too. If the game already runs, it has to be started again. A game that was set up by
a Tera Modder in another folder is used without asking. The folder can also be set under Settings → "Phoenix folder
(Binaries)", or with:

```powershell
tera-modder phoenix install                 # or with --game "<Phoenix>\Binaries"; later starts update the script
tera-modder phoenix uninstall               # takes it out again; the window asks the next time it starts
tera-modder run
```

JavaScript mods for Phoenix go in `mods/p100` or `mods/phoenix` (import them under My Mods → "Import from Toolbox" from
the Phoenix toolbox). They run on the bridged packets like on the other patches: their hooks are requested
from Noctenium, and their sends go out with the packet or by themselves. Every connection to a game server starts with
fresh mods, and several games can run at the same time. The game stays connected when Tera Modder stops, and has its
mods again when it starts; mods that need to know the character (skill predictions, for example) work again after the
next login. Their game data comes from
`data/phoenix/datacenter.json.gz`, the names of the system messages from `data/phoenix/opcodes/sysmsg.376012.map` (on the
other patches the client-interface DLL supplies them).

The mod `external-interface`, which hands the packets to Shinra Meter, stays out of Phoenix games (`BUILT_IN` in
`modhost/lib/mod-manager.js`): Noctenium does the same at the same address, `127.0.0.60:5301`. It still runs for other
P100 games.

Then start the game. Don't run the Phoenix toolbox, Noctenium Elixir or Toolbox Classic+ at
the same time: the game talks to only one of them, whichever set it up last. After changing from one to the other, or if
the bridge does not connect, restart the game once: Noctenium reads the script only when it starts.

## Configuration (`tera-modder.json`)

| Key | Default | |
|---|---|---|
| `dataDir` | `data` | one folder per profile |
| `logLevel` | `info` | or any tracing filter; `RUST_LOG` overrides |
| `logToFile` | `true` | `logs/tera-modder.log` |
| `proxyListenIp` / `proxyListenPort` | `127.0.0.20` / `39750` | where per-server proxies listen (one port per server) |
| `noslstags`, `removecounters`, `noserverautojoin` | `false` | same as Toolbox |
| `clientInterface` | on, `127.0.0.10:39740` | `injectDll` and `gpkMods` (both on, see [GPK mods](#gpk-mods)), `dllFrom`; also for the OSTO launcher's shim, see `osto link` |
| `sls`, `redirects` | empty | see above |
| `noctenium` | on, port 39741 | `gameBinaries` (the folder with `noctenium.exe`), `autoinstall`, `packetTimeoutMs` (100: how long a packet waits for the mods before it goes on unchanged), `profile` |
| `divert` | on, port 39745 | `dir` (WinDivert files), `listenPort`, `targets` (`name`, `address`, `profile`, `process`, `viaRoutingTool`); only with `targets`, needs admin |
| `divert.chain` | on, port 39746 | `via` (routing tools), `upstreamAs` (name the helper runs as; empty: connect directly); also without `targets` |
| `jsMods` | on | `node`, `folders` (per profile, default `mods/<profile>`), `dataCenter` (per profile, default `data/<profile>/datacenter.json.gz`), `publisher`, `language`, `autoUpdate`, `checkCertificates`, `devMode` |
| `gui` | | the window: `language`, `theme`, `autostart`, `adminAtStart`, `checkVersion`, `tray`, `logTimes`, `cleanLog`, `debugLog`, `phoenixLater` |
| `mods.packet-logger` | off | logs every packet to `logs/packets.log`, decoded; `filter` = list of packet names |

## JavaScript mods (Tera Toolbox mods)

Tera Modder runs existing Tera Toolbox mods in a Node.js process (`modhost/`). The download brings its own
Node.js in `node\node.exe`, as Toolbox brings its Electron, so nothing needs installing; without it Tera
Modder uses `node` from the PATH, and `jsMods.node` can name another one. Tera Modder keeps the networking, encryption and packet integrity; the mod host gets only
the packets its mods hook and answers each one, so mods behave as in Toolbox: hook order and filters,
`raw` / `event` / versioned hooks, `mod.send` / `toClient` / `toServer`, timers, settings with migrators,
`mod.require` between mods, the `command` and `tera-game-state` core mods, legacy mods. Packets are read
and written by Toolbox's own parser (`tera-data-parser`, ISC, in `modhost/node_modules`).

Mods live in `mods/<profile>` (one folder per mod, as in Toolbox). P100 and Phoenix share one folder, because Phoenix
runs P100 mods: the one of `mods/p100` and `mods/phoenix` that has mods (`mods/p100` if neither has), shown as one
patch, **P100**, in the window. To keep them apart, put mods in both folders or name one in `jsMods.folders`.
Copy mods from a Toolbox install:

```powershell
tera-modder import-mods --profile p31 --from "<toolbox folder>" --only command,tera-game-state,library,Skill-Prediction,party-buff-filter,tp
```

Without `--only` every mod is copied. Existing mods (and their settings files) are kept unless `--force`.

`mod.queryData` (game data) comes from the game itself in Toolbox: its client-interface DLL looks it up. Tera Modder is
quicker and ships the part of the game's DataCenter that mods query: `data/<profile>/datacenter.json.gz`
(1 to 3 MB instead of the DataCenter's gigabytes; there are packs for P31, P33, P115 and Phoenix, which P100 uses too; `tera-game-state` can't log in without its `UserData`).
For a sheet that is not in it, and for a patch without a pack (P46), the running game is asked through the DLL, as in
Toolbox (while the game starts, the answer waits for the DLL); the first time, the log (debug lines) says what was found and how long it took. Without the DLL such a question
finds nothing.

To build a pack, unpack the client's DataCenter with Novadrop (`novadrop-dc unpack`) and run:

```powershell
tera-modder dc-extract --profile p31 --from "<unpacked DataCenter folder>"
```

It keeps the sheets and attributes listed in `crates/tera-modder-core/src/dcpack.rs` (`UserData`,
`ContinentData`, `ItemData`, `StrSheet_Item`, `Abnormality`, `StrSheet_Abnormality`, `StrSheet_Crest`,
`StrSheet_Dungeon`, player `SkillData`, `SkillIconData`, `EventMatching`, and what the mods under Get More Mods ask
for, such as `StrSheet_Collections` and `AchievementList`; so far only the P115 and Phoenix packs have these. Only the
Phoenix pack has what ping removers look up: `WorldData`, `SkillHotKeyData`, `CustomizingItems`, `Passivity` and `NpcData`);
add to the list when a mod queries something else. Queries work as Toolbox documents them, with several conditions, the comparison
operators and lists of values (`node tools/datacenter-test.js`). `jsMods.dataCenter.<profile>` can point at a pack file or a folder of XML sheets
instead.

### Get More Mods

The GitHub symbol of a mod, here and under My Mods, opens the repository its download address belongs to
(`github_page` in `jsmods.rs`). An installed mod without `servers` in its `module.json` gets it from
its `supportUrl`, else from the mod of the same name in `own` below (not from a group with a `tag`: that is a server's
own edition). Mods from elsewhere have no symbol.

The badges OSTO, Phoenix and Classic+ stand behind a mod's name in both places. Under My Mods the download address
decides (`add_listed` in `getmods.rs`), so the normal edition of a mod that OSTO has too gets none. For a mod that has
no address in its `module.json`, installing it notes the address as `from` in its `module.config.json`.

`modhost/modlists.json` holds the two lists, chosen by the client's architecture (a new 32-bit or 64-bit patch
gets its list on its own):

- `sources`: Tera Toolbox's own mod lists, downloaded when the tab opens. 32-bit: the Classic Toolbox's for P31 and P33,
  the Play Tera Toolbox's for P46 (`patches`: only there); 64-bit:
  the P100 and the original Toolbox's together (a mod in both is taken from the P100 list, on P115 from the
  original one).
- `library`: where that mod comes from for mods that use it (`mod.require.library`) without naming it in their
  `dependencies`, because some Toolboxes bring it along.
- `own`: groups of mods Tera Modder lists itself: DTmaik's public mods, OSTO's versions of 25 mods for P115 (tested for its
  client, from [osto-mods-115](https://github.com/auswahlehn/osto-mods-115), in place of the ones in the lists above), OSTO's ping remover
  ([osto-pr](https://github.com/auswahlehn/osto-pr), a [compiled mod](#compiled-mods-compatibility-mode)) and the OSTO Shinra Meter (with permission) for P31 and P115,
  the one of Tera Classic Toolbox for P33 and the Play Tera one for P46, and mods for Phoenix from their author's own server (`patches`: only there; `tag`: their
  badge; `mb`: the size, for big ones). To add one, enter its name,
  description and download address (the folder with its `module.json` and `manifest.json`); version and
  description are read from its `module.json` when the tab opens. `conflicts` may name mods it can't run with, `note`
  is put before its description. `editions` names mods it needs in the edition it names itself: Skill Prediction
  (Classic+) runs only with the `library` made for Phoenix, which takes the place of the one that is there.
- `core`: where `command` and `tera-game-state` come from; they are installed with the first mod. P115 needs
  builds of its own: they come with Tera Modder (`modhost/core/p115`, from the OSTO toolbox, with the permission of
  OSTO's operator) and are also added to a P115 mods folder that lacks them.
- `alternatives`: groups of mods that do the same job, of which only one can run, for those that don't say so in their
  `conflicts`. A mod that can't run with one in use is greyed out in the tab, with the reason.
- `starter`: the starter packs on Home, per patch: `on` is chosen to begin with, `more` is only offered. Mods with
  an `mb` are downloaded last, so that the others can be used meanwhile.
- `phoenix`: the patches Phoenix belongs to. Phoenix is built on patch 100 and takes the P100 mods. Mods made for
  it get a badge and a section of their own on top, installed or not: those whose name, description or keywords say "Phoenix" or "Classic+", and
  entries with a `"tag"`.
- `hidden`: mods that are left out (`patches`: only there), and why: not able to start on that patch, gone from their
  servers, made of GPK files only, or without effect in Tera Modder.

A mod is downloaded into a hidden folder first, checked against the hashes in its manifest, and moved into the
mods folder when it is complete, so a failed download leaves nothing behind. A file whose download breaks off
is tried again; only a download that stands still is given up. Only `https` addresses are used. The
mods in the Toolbox lists are other people's programs and run with your rights, as in Tera Toolbox.
`node tools/getmods-test.js` tests this with a made-up internet.

Mods for Toolbox Classic+ (Phoenix) may name a `settingsFile` without a `settingsVersion`; Tera Modder loads and saves
those settings too, and writes the file only when they changed (`node tools/mod-settings-test.js`).

### Compiled mods (compatibility mode)

Some mods come as V8 bytecode (`.jsc` files, made with bytenode or the like). Bytecode runs only in the very version of the
JavaScript engine it was made with, and for Tera Toolbox that is Electron 11.0.5 (V8 8.7.220.29, Node.js 12.18.3), in the P31
Toolbox as well as in the one for P100. Tera Modder's Node.js refuses it.

If a patch has such a mod switched on when Tera Modder starts, all mods of this patch run in that Electron, in a second
mod host process next to the normal one. It is used as a plain Node.js (`ELECTRON_RUN_AS_NODE`), without any window. All
mods of the patch, because they use each other (`command`, `tera-game-state`, `library`) and every packet would have to go
through two programs otherwise. The other patches stay in the normal process.

- A mod needs it if it has `.jsc` files with the mark of this engine (bytes 4 to 8 of the file) and none with that of Tera
  Modder's Node.js. Both marks are in `modhost/engine.json`; after an update of Node.js, `node tools/engine-test.js` says that
  `nodeBytecode` has to be changed.
- The engine is downloaded from Electron's releases on GitHub when it is needed for the first time (78 MB, checked against
  the SHA-256 in `modhost/engine.json`). Eight of its files are kept, in `electron` (about 140 MB).
- Loading such a mod while nobody plays starts Tera Modder again, with the engine. While a game runs, the window says what
  to do.
- Other mods have no `.jsc` files and check the version of Node.js themselves ("incompatible node version"). Tera Modder knows
  them by this message when they are loaded, notes it in their `module.config.json` (`toolboxEngine`: the version of the mod,
  as a newer one may be different) and starts the mods of the patch again in the engine, by itself.
- `jsMods.compat: false` switches it off. `jsMods.compatAlways: ["p31"]` uses it for a patch in any case, for mods that
  Tera Modder doesn't recognize.
- `modhost/compat/old-node.js` adds what the old Node.js lacks (`fs.rmSync`, `fetch`, ...). Mod updates are always done by
  the normal process.
- `TM_ELECTRON=<electron.exe> cargo test -p tera-modder-core --test js_mods --test gpk` runs these tests in the real engine;
  without it the second process is Node.js again. `node tools/bench/run.js` measures this mode, too.

A mod that asks for a licence or an activation of its own does so here as well.

### Changing mods while playing

Mods can be added, stopped and reloaded without restarting Tera Modder or the game. In the chat (the
TeraModder channel `/8`, or with `!` in any chat):

- `tera ui`: Tera Modder's window for the game (see above); `tera ui <mod>`: the window of a mod.
- `tera load <mod>`: load a mod: one you just copied into the mods folder, or a switched-off one. It runs in
  every open game connection right away.
- `tera unload <mod>`: stop it everywhere (its settings are saved).
- `tera reload <mod>`: load its code fresh from disk (handy while writing a mod). What the mod knows stays, if it has
  `saveState` and `loadState`, as with Toolbox's reload: every game connection gets its own state back.
- `tera list`: the mods that run.

Mods that were just copied into the mods folder show up by themselves in `tera ui` and under My Mods, as not loaded and
with a button that loads them. Nothing starts without that button: a mod is a program, and it may still be copied. While
one of the two windows is open, the folders are looked at every 1.5 seconds. Mods that could not be loaded when Tera
Modder started are listed the same way. Loading a mod this way (or with `tera load`) also loads the mods it needs, if they
are in the folder and switched on; one that conflicts with a running mod is not loaded, and the window says why.

Under My Mods the on/off switch does the same while Tera Modder runs, and the arrow next to it reloads a mod. The
trash symbol deletes a mod with its settings: a running one is stopped first, and it goes into the Recycle Bin. A mod
that others need stays, as do `command` and `tera-game-state`.
Switching a mod off and on again keeps no state, because the game goes on in between. A `saveState` or `loadState` that
fails is written to the log, and the mod is reloaded without it (`node tools/mod-manager-test.js`).
`command` and `tera-game-state` can't be stopped (the other mods need them). A mod loaded mid-game hasn't seen
the login: what it only learns from login packets it knows after the next character change; mods that ask
`tera-game-state` work at once. Toolbox's `proxy load/unload/reload` commands still exist too.

### Speed compared with Tera Toolbox

`tools/bench/run.js` puts Tera Toolbox's own proxy engine (from a Toolbox folder, on its own Electron
runtime) and Tera Modder between a fake P31 server and client with the real handshake and cipher, with the
same mods, and measures the time each packet takes through the proxy, the CPU time and the throughput:

    cargo build --release && cargo build --release --example proxy_bench
    node tools/bench/run.js "<Tera Toolbox folder>" <mods folder> [rounds] [scale]

With 49 of a player's own P31 mods, five rounds in turn (21 December 2026):

| | Tera Toolbox | Tera Modder |
|---|---|---|
| Normal play, typical packet | 569 µs | 557 µs |
| Normal play, slowest 1 % | 868 µs | 763 µs |
| A lot going on, typical packet | 622 µs | 552 µs |
| A lot going on, slowest 1 % | 1075 µs | 809 µs |
| Processor use in normal play | 8.9 % of a core | 5.4 % of a core |

The 12 µs in normal play are within what varies from run to run; against a ping of 30 to 100 ms neither can be felt. The
packets per second the benchmark prints jump too much to compare.

What keeps packets moving:

- All game connections and the link to the mod host run on one thread of their own
  (`tera-modder-net/src/traffic.rs`); nothing else in the program can hold it up. While the mods look at
  packets it waits for their answer awake (up to 0.2 ms), because falling asleep and being woken takes as long.
- Packets that arrive together go to the mod host together (one round trip, one answer). If a mod takes longer than 3
  seconds, they go on unchanged and the log has a warning.
- The mod host's hook dispatcher keeps a ready list of hooks per opcode, and builds the objects hooks get
  with constructors compiled per packet definition (`$fake` and the like are on their prototype). It runs
  hooks in the same order and with the same results as Toolbox's (`node tools/dispatch-test.js` checks the
  rules).
- Like Toolbox, Tera Modder, its mod host and its relay helper run at high process priority, so Windows wakes
  them right away when a packet arrives.

### Mod updates

When Tera Modder starts it updates the mods from their own update servers, as Tera Toolbox does
(`jsMods.autoUpdate`, on by default; Settings → "Update mods when Tera Modder starts"). It uses the same
format: `servers` in `module.json`, each with a `manifest.json` listing the files and their SHA-256.

- Changed and missing files are downloaded and checked against the manifest's hash. Files the manifest marks
  `"overwrite": false` (settings the user edits) are only downloaded when missing.
- A mod with `disableAutoUpdate` (in `module.json`, or `module.config.json`, which the arrows icon under
  My Mods writes) is left as it is.
- A mod folder holding only a `module.json` is installed in full, so a mod can be installed by dropping its
  `module.json` into the mods folder. Missing dependencies are installed from their `module.json` URL.
- Unlike Toolbox, server certificates are checked, and a manifest can't write outside its mod's folder. With
  `jsMods.checkCertificates: false` (Settings → "Check the certificates of mod servers") mods are also downloaded from a
  server whose certificate is expired or wrong, with a warning in the log. It is only about these downloads: requests
  that mods make themselves are checked as ever.
- Without internet there is one warning, and the mods start as they are.

`node tools/updater-test.js` tests this against a local update server.

The `command` mod's chat channel is called `TeraModder` (`jsMods.channelName`); a name you set in the mod's
own settings stays. Mods that read Toolbox's own `bin/config.js` get a stand-in with Toolbox's defaults.

The mod host talks to Tera Modder over a named pipe (`modhost/lib/link.js` describes the frames). Packets no
mod hooks never reach Node.js. `node tools/modhost-smoke.js` with `BENCH=1` measures the round trip.

Camera shake (`configureCameraShake`) and window flashing (`flashWindow`) need code inside the game.
Tera Modder loads Tera Toolbox's client-interface DLL into P31, P33, P46, P100 and OSTO P115 games, as Toolbox does
(`clientInterface.injectDll`, on by default; Settings → Games). The DLLs ship in `client-interface/`
(`clientInterface.dllFrom` takes them from a Tera Toolbox folder instead). Protected clients and clients Tera Modder doesn't
recognise are never touched. It writes a `TeraToolbox.json` next to the game's exe so the DLL connects to Tera
Modder instead of Toolbox; the file is removed again when the game or Tera Modder ends. Servers WinDivert
redirects (Settings → More game servers) keep their entries in the server list the DLL asks for.

Mods that read the keyboard with `iohook` (Skill Prediction's omnidirectional movement, for example) work
although iohook's native addon exists only for Toolbox's Electron: the mod host gives them a stand-in, fed
by a keyboard hook in a copy of Tera Modder (`key-hook`). It reports key down and key up, not mouse events.
Electron's `globalShortcut` (proxy-menu, pinger) works the same way; unlike in Toolbox the game gets the key too.

Programs that mods start (Shinra Meter, for example) get the rights Tera Modder has, also those that ask for administrator
rights, because they were made for a Toolbox that runs as administrator (`__COMPAT_LAYER=RunAsInvoker`). The helper program
of the mod `ping` is not started: it looks for the server's connection in the wrong process here, and the mod measures by
asking the game server instead.

### GPK mods

GPK files (packages with changed interface, models or sounds) work with P31, P33, P46, P100 and OSTO P115, through
the client-interface DLL; not with Phoenix, which has none. They come from mods, as in Toolbox (`install(installer)` with `installer.gpk(file, name)`, or
`mod.installGPK` in old client mods), and from the folders `gpk/p31`, `gpk/p33`, `gpk/p46`, `gpk/p100` and `gpk/p115` for loose files; those win against a
mod. `clientInterface.gpkMods: false` (Settings → Games) switches all of them off.

- The DLL holds a game that is just starting. Tera Modder copies the files to `S1Game/CookedPC/_TeraMod` meanwhile, tells
  the DLL (`installgpks`) and lets the game go on. A game that ran before Tera Modder gets none.
- P31 (and P46, not yet tried) looks for packages itself: of two with the same name it takes the one whose folder comes first in the alphabet, and
  the underscore comes before the letters. For P115 the DLL writes package lists that point to the files (`pm` and `cpm`,
  in the same folder) and has the game read those.
- Files for another patch are left out (P31 and P46 read package versions up to 610, P115 from 897), and of two files with one
  name the second. The log says so.
- When the game ends the folder is removed; with several games of one client, when the last one ends. If Tera Modder is
  closed first, `gpk-installed.json` remembers the folder and it is removed at the next start.

`node tools/gpk-test.js` and `cargo test -p tera-modder-core --test gpk` test this on made-up clients.

### Mods with windows

Mods open windows with Toolbox's `tera-mod-ui`; Tera Modder's window shows them, with its own look, theme and
language. With `tera-modder run` there are none (`TeraProxy.GUIMode` is false, as in Toolbox's console version).

- `Settings`: a window made from a list of fields: `bool`, `range`, `number`, `string`, `select`, and from Toolbox
  Classic+ `label`, `button` (event `click`) and `tooltip`. The mod gets the same `update` events on the same
  settings object as in Toolbox.
- `Host`: a page of the mod's own. It is loaded from the mod's folder with `tera-mod-ui`'s `Renderer`, Electron's
  `ipcRenderer` and `require` for its own files; Node's modules (`fs`, …) are not there, and it can call nothing
  of Tera Modder.
- Menus that a mod makes for the game's own notice window (`S_ANNOUNCE_UPDATE_NOTIFICATION`, text with
  `admincommand:` links) open in Tera Modder's window instead, for every mod (`modhost/lib/mod-menus.js`): the page is
  taken apart into headings and rows, a click runs the link's commands, and what the mod sends then takes its place.
  The buttons in `tera ui` and My Mods are there for mods that have a chat command with `ui` or `gui`.
- For mods without a window, or with a menu that a form does better, Tera Modder brings one
  (`modhost/forms/<mod name>.js`). Every mod in Get More Mods with chat commands has a window, its own or such a
  form. It works through the mod's chat commands and settings; of a mod that only says in the chat what is switched on,
  it remembers that. `<command> ui` opens it (`!pot ui`, `!fps ui`, …).
  For FPS Utils (`!fps`) and TERA-Guide (`!guide ui`) it takes the place of the mod's own menu.
  Longer answers of a mod (`modhost/lib/readable.js`) open as a list over the form.
- A mod can also bring such a form in its own folder, see [A window for another mod](#a-window-for-another-mod).

With two games open, a mod has a window for each, with the character's name in the title. The messages are
described in `modhost/lib/mod-windows.js`; `node tools/mod-windows-test.js` tests the mod host's side.

### A window for another mod

The mods themselves are not changed, so their updates don't matter and one form serves every patch. A form reads the
mod's settings and works through its chat commands; what the mod answers shows in the window instead of the chat:

```js
const { T, toggle, color } = require('../lib/form-fields');

module.exports = {
    commands: ['ts'],                 // only for a mod that has these commands
    // file: 'settings.json',         // for settings the mod keeps in a file of its own
    fields: ({ s }) => [              // s: the mod's settings
        toggle(T('With seconds', 'Mit Sekunden'), s.seconds, () => 'ts seconds'),
        color(T('Color', 'Farbe'), s.color, v => `ts color ${v}`),
    ],
};
```

A field whose setting this version of the mod does not have is left out. The kinds of fields are in
`modhost/lib/form-fields.js`, the rest is described in `modhost/lib/mod-forms.js`.

A mod can bring its window along: put the same code into a file `tera-modder-window.js` in the mod's own folder. The
`require('../lib/form-fields')` stays as it is, Tera Modder puts its own there. The file counts before a window of
Tera Modder for a mod of that name, gets its updates with the mod, and `!tera reload <mod>` reads it again. If it has a
mistake in it, the mod runs without the window and the log says why. Tera Toolbox ignores the file.

### Not available

Electron's own `BrowserWindow`, DLLs of client mods (`installer.dll`), and GPK files for Phoenix.

`node tools/modhost-smoke.js [dataCenter]` loads `mods/p31` without Tera Modder and feeds it a few packets
(`PROFILE=phoenix` for `mods/phoenix`).

## Writing a mod in Rust

```rust
use tera_modder_net::{Action, HookOptions, ModContext, NetworkMod};

struct Hello;

impl NetworkMod for Hello {
    fn name(&self) -> &str { "hello" }
    fn load(&self, ctx: &mut ModContext<'_>) -> anyhow::Result<()> {
        ctx.hook_packet("C_CHAT", None, HookOptions::default(), |hctx, ev| {
            if ev.get("message").and_then(|m| m.as_str()) == Some("!hi") {
                let mut msg = tera_modder_protocol::Value::object();
                msg.set("channel", 0u32);
                msg.set("name", "Tera Modder");
                msg.set("message", "hello!");
                hctx.send_to_client("S_CHAT", tera_modder_protocol::DefVersion::Latest, msg);
                return Action::Block;
            }
            Action::Pass
        })?;
        Ok(())
    }
}
```

Hooks follow Toolbox's rules: `order`, the `fake`/`incoming`/`modified`/`silenced` filters, raw hooks
(`hook_raw`, `"*"` for every packet), event hooks, timers (`set_timeout`, `set_interval`) and
`on_unload`. A hook that panics is logged and skipped. Register mods in `mods::builtin_mods`
(crates/tera-modder-core/src/mods.rs).

## Layout

```
crates/tera-modder-crypto     cipher, key schedule, packet integrity
crates/tera-modder-protocol   .def/.map parsing, data folders, packet reader/writer
crates/tera-modder-net        framing, dispatcher + mod API, proxy connection
crates/tera-modder-core       config, profiles, client interface, SLS proxy, Phoenix bridge, built-in mods
crates/tera-modder-cli        the tera-modder binary (command line)
crates/tera-modder-gui        TeraModder.exe, the window (Tauri; the page is in ui/)
noctenium/                    the Phoenix Bridge, our script in the Phoenix game (see its README)
tools/                        scripts that produce test vectors from the original Toolbox code

```

## Tests

```powershell
cargo test --workspace
```

* Cipher, key schedule and both integrity variants are checked byte-for-byte against vectors produced by the
  original native modules (P100 and OSTO builds). Regenerate them with
  `ELECTRON_RUN_AS_NODE=1 "<P100 toolbox>\node_modules\electron\dist\electron.exe" tools\gen-crypto-vectors.js` (the toolbox folders come from `TB_P100`, `TB_OSTO`, ...).
* The packet reader/writer is checked against the original `tera-data-parser` on every definition of all four
  toolboxes, about 13,000 cases (`node tools/gen-protocol-vectors.js`). These tests read the definitions from the reference
  toolbox folders and are skipped if they are missing.
* End-to-end tests run a mock client and a mock game server with the real handshake and cipher through the
  proxy, for each patch. They cover the client-interface path (P100, P115), the SLS path (P31), and the
  Phoenix bridge with a made-up game. They use the imported `data/` and are skipped without it.
* `tests/phoenix_js_mods.rs` also runs the real `phoenix-bridge.js` in Bun, loaded from the game's `bunfig.toml` as
  Noctenium does it, with a made-up Noctenium around it (`tests/common/noctenium.js`). It is skipped without
  [Bun](https://bun.sh) on the `PATH`.
