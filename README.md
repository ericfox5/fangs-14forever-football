# Fang's 14Forever for NCAA Football 14 (PS3, RPCS3)

![Fang's 14Forever](docs/img/14forever-logo.png)

**14Forever** is Fang's mod that brings NCAA Football 14 up to date: **138 FBS teams**, 2026 rosters and modern
dynasty features. It is built on College Football Revamped V21. Fang made 14Forever. He has stopped working on it and
gave Eric Fox permission to share it, so it is here for everyone.

The installer turns your own copy of **NCAA Football 14 for PS3** into 14Forever, as a separate game in RPCS3. Your
NCAA Football 14 install and its saves are not changed.

**Fang's 14Forever 1.0.0** is Fang's 14Forever 0.1 ("2026 Dynasty Edition") with a few fixes, for RPCS3. Road to
Glory is not in this version; it comes in a later update.

## What you get

- **138 FBS teams**, 12 more than the original game, with 2026 rosters matching College Football 27 overall ratings.
- **Dynasty:** playoff fields of up to 32 teams with an in-game playoff bracket, a revamped playoff ranking, a
  transfer portal in off-season recruiting, a simple NIL system, five-year eligibility, new player progression and
  jersey numbers that look real.
- **Gameplay:** modern overtime rules, spin and juke moves for computer players and new depth chart roles.
- **Recruiting:** a recruiting overhaul with millions of possible names and wider recruiting races.
- **Look:** a new menu look, updated logos, thousands of player portraits and score bugs that match the home team's
  conference (ESPN, SEC Network, CBS, FOX and more).
- **Fixes in this version:**
  - The 12 added teams are in alphabetical order in team select, with the other teams.
  - Jacksonville State, Sam Houston, Kennesaw State, UConn and UMass have uniforms of their own (they wore other
    teams' uniforms before).
  - 20 more Army uniforms.
  - Uniform list fixes for UConn (shoes), Army, Navy and Western Michigan.
- **Its own game:** 14Forever has its own title id (F14F00138) and its own saves. It can be installed next to your
  NCAA Football 14, the [FCS mod](https://fcs-mod.online),
  [D2 Football](https://github.com/ericfox5/division-2-football-mod),
  [D3 Football](https://github.com/ericfox5/division-3-football-mod) and
  [NAIA Football](https://github.com/ericfox5/naia-football-mod).

## What you need (RPCS3)

- Windows 10 or 11 and [RPCS3](https://rpcs3.net) with **NCAA Football 14 (BLUS31159)** and its **1.02 update**
  installed and working.
- The game can be **unmodded** or have **College Football Revamped V21** on it. The installer reads only the parts of
  the game that mods leave alone and does not change your game. If it stops and says a game file is missing or
  changed, please open an issue.
- About 12 GB of free disk space for the game, plus about 7.1 GB for the data the installer downloads (about
  8.3 GB from an unmodded game).

## Downloads

The [latest release](https://github.com/ericfox5/fangs-14forever-football/releases/latest) has:

- **14Forever.exe**: the installer. It downloads the game data itself: about 7.1 GB (8.3 GB from an unmodded
  game). The data files are in separate `data-` releases; you do not need to download them.
- **SHA256SUMS**: the checksum of 14Forever.exe.

## Install (RPCS3)

1. Download **14Forever.exe** from the
   [latest release](https://github.com/ericfox5/fangs-14forever-football/releases/latest).
2. Close RPCS3.
3. Double-click **14Forever.exe** and press **Next**. If Windows says "Windows protected your PC", click
   **More info**, then **Run anyway**.
4. Choose your RPCS3 folder with **Browse...** if the installer did not find it.
5. Press **Install**. It downloads the game data, checks your files and builds the game. This takes several
   minutes plus the download.
6. Press **Finish**, open RPCS3 and start **Fang's 14Forever** from the game list. The first start takes a few
   minutes while RPCS3 prepares the game.

Start a new dynasty to get every 14Forever feature. Running 14Forever.exe again repairs or finishes an install. The
downloaded files are not needed to play and may be deleted afterwards.

## RPCS3 settings

Fang tested 14Forever with these (right-click the game in RPCS3, then **Create Custom Configuration**):

- **GPU:** Renderer Vulkan, Resolution Scale 200-250% (as your graphics card allows), Vblank Rate 120, Stretch To
  Display Area on, Asynchronous Queue Scheduler Safe.
- **CPU:** PPU and SPU Decoder Recompiler (LLVM), SPU Block Size Safe, Preferred SPU Threads 2, SPU loop detection
  off, Accurate SPU Reservations on.

## Uninstall (RPCS3)

1. Delete the `Fang's 14Forever` game folder (the installer shows where it is).
2. Delete `dev_hdd0\game\F14F00138` in your RPCS3 folder. 14Forever saves are the `F14F00138-...` folders in
   `dev_hdd0\home\00000001\savedata`.
3. In RPCS3, right-click Fang's 14Forever and remove it from the game list.

## Real PS3 (HEN or CFW)

There is no real-PS3 version in this release.

## Known limits

- 14Forever 0.1 was still a work in progress: some newer teams have no stadium of their own, and some score bugs and
  transitions are unfinished.
- UMass wears community-made grey and white uniforms; its maroon set is not included.
- Saves made with Fang's own 14Forever installer (NCAA Football 14 saves) do not show up here: this version has its
  own saves.
- Road to Glory is not in this version.

## Credits

- **14Forever is made by Fang.** Eric Fox (Fox Bros) shares it with his permission.
- 14Forever is built on **College Football Revamped V21**; all credit for that foundation goes to the CFBR team. The
  download for an unmodded game also carries College Football Revamped V21 pieces.
- As credited by Fang: field and bowl game art by FootballGamer42 (FBG); New Mexico State and Delaware uniforms by
  The Blue Mist; Sacramento State uniforms by FTk Ray; Liberty uniforms by mdotjenkins; more community uniforms from
  the NCAA 14 modding community.
- The uniforms for Jacksonville State, Sam Houston, Kennesaw State, UConn, UMass and the extra Army uniforms are
  community files shared in the NCAA 14 modding community. Their makers are not named in the files; if you made one,
  please open an issue so we can credit you.
- Installer by Fox Bros, from the [FCS mod](https://fcs-mod.online) project.
- Thanks to the RPCS3 team and the NCAA 14 modding community.
- NCAA Football 14 is (c) Electronic Arts. This is a free fan project, not affiliated with or endorsed by EA, the
  NCAA or any school or conference.
