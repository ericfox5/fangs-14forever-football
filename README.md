# Fang's 14Forever for NCAA Football 14 (PS3, RPCS3)

![Fang's 14Forever](docs/img/14forever-logo.png)

**14Forever** is Fang's mod that brings NCAA Football 14 up to date: **138 FBS teams**, 2026 rosters and modern
dynasty features. It is built on College Football Revamped V21. Fang made 14Forever. He has stopped working on it and
gave Eric Fox permission to share it, so it is here for everyone.

The installer turns your own copy of **NCAA Football 14 for PS3** into 14Forever, as a separate game in RPCS3. Your
NCAA Football 14 install and its saves are not changed.

**Fang's 14Forever 2.0** is Fang's 14Forever 0.1 ("2026 Dynasty Edition") with a few fixes, for RPCS3. New in 2.0:
[Road to Glory](#road-to-glory), a career mode from high school to college, with a Transfer Portal to our other mods.

![Road to Glory on the main menu](docs/img/rtg/01-menu.jpg)

## What you get

- **138 FBS teams**, 12 more than the original game, with 2026 rosters matching College Football 27 overall ratings.
- **Dynasty:** playoff fields of up to 32 teams with an in-game playoff bracket, a revamped playoff ranking, a
  transfer portal in off-season recruiting, a simple NIL system, five-year eligibility, new player progression and
  jersey numbers that look real.
- **Gameplay:** modern overtime rules, spin and juke moves for computer players and new depth chart roles.
- **Recruiting:** a recruiting overhaul with millions of possible names and wider recruiting races.
- **Look:** a new menu look, updated logos, thousands of player portraits and score bugs that match the home team's
  conference (ESPN, SEC Network, CBS, FOX and more).
- **Road to Glory** (new in 2.0): create a player at any position, play a high school season, sign with an FBS school
  and play his career season after season. Move him to another school, or to one of our other mods, through the
  **Transfer Portal**. See [Road to Glory](#road-to-glory).
- **Fixes since Fang's 0.1:**
  - The 12 added teams are in alphabetical order in team select, with the other teams.
  - Jacksonville State, Sam Houston, Kennesaw State, UConn and UMass have uniforms of their own (they wore other
    teams' uniforms before).
  - 20 more Army uniforms.
  - Uniform list fixes for UConn (shoes), Army, Navy and Western Michigan.
  - Memphis and UNLV gloves and Notre Dame number placement fixed (2.0).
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
- About 13 GB of free disk space for the game, plus about 8.9 GB for the data the installer downloads (about
  10.2 GB from an unmodded game).

## Downloads

The [latest release](https://github.com/ericfox5/fangs-14forever-football/releases/latest) has:

- **14Forever.exe**: the installer. It downloads the game data itself: about 8.9 GB for a new install (10.2 GB from an
  unmodded game), about 1.2 GB to update 1.0.0. The data files are in separate `data-` releases; you do not need to download them.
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

**Updating from 1.0.0:** run the new 14Forever.exe; it downloads only what changed and does not touch your saves.

## Road to Glory

Road to Glory is the third tile on the main menu, next to Play Now and Dynasty.

| | |
|---|---|
| ![Create a player and pick your high school](docs/img/rtg/02-create-player.jpg) | ![A high school game](docs/img/rtg/03-high-school.jpg) |
| ![Signing Day offers](docs/img/rtg/04-signing-day.jpg) | ![Playing as a punter](docs/img/rtg/05-punter.jpg) |
| ![The Transfer Portal](docs/img/rtg/06-transfer-portal.jpg) | ![Transfer Portal: Choose Your New School](docs/img/rtg/07-new-school.jpg) |

**Start a career:**

1. On the main menu choose **Road to Glory**, then **Create New Player**.
2. Pick any position, kicker, punter and offensive line included. Under **Your School**, pick one of 64 made-up high
   schools; each has its own uniform and logo, and the preview shows your player in it.
   Kickers, punters and linemen play high school with ratings that fit the Tendency you pick here (Power, Balanced,
   Accurate; Run Block, Balanced, Pass Block), and start college with them.
3. Play your high school season. Good games earn recruiting points and scholarship offers.
4. On **Signing Day**, pick one of the schools that offered you a scholarship and sign.
5. Play his college career week by week: practice, play the games and reach the goals for his position. Kickers,
   punters and linemen get their own goals and earn Skill XP in practice too, and the camera stays close behind them
   from the first snap.

**Use Existing Player** starts a career as any player on any team's roster instead.

Save with **RTG SETUP > Save Road to Glory**. Road to Glory saves (`F14F00138-RG4-...`) are separate from your
dynasties. A career carries on into the next season; between seasons the game works through the off-season on its
own.

### Transfer Portal

1. After your team's last regular-season game, choose **RTG SETUP > Transfer** and pick a save slot. Your player goes
   into the transfer portal.
2. On the main menu choose **Road to Glory > Transfer Portal**. It shows the players in the portal from Fang's
   14Forever and from [D2 Football](https://github.com/ericfox5/division-2-football-mod),
   [D3 Football](https://github.com/ericfox5/division-3-football-mod),
   [NAIA Football](https://github.com/ericfox5/naia-football-mod) and the [FCS mod](https://fcs-mod.online), when
   they are installed in the same RPCS3. The other mods join the portal as their Road to Glory versions come out
   (D2 Football 3.0, D3 Football 5.0, NAIA Football 3.0 and FCS 5.0).
3. Pick a player. **Choose Your New School** shows his last season, his class for next season and the schools that
   offer him a spot; the School row lets you pick any other school too, and the preview shows him in its uniform.
4. Commit. His new career starts the next season at that school. His ratings are scaled by position to his new
   division, he keeps his class (a junior becomes a senior), and he takes his place on the depth chart by rating.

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
- Road to Glory: in a long career, team rosters get a little smaller each season, and the high school coin toss
  still says "College Football".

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
- Road to Glory and Transfer Portal menu art by Eric Fox. Road to Glory high school uniforms use the uniform templates
  by Mith, the stripe template by YD and adidas WVN A1/Tiretread templates by Slab.
- Road to Glory high school wordmarks are lettered with open-license fonts (SIL Open Font License): Graduate (Eduardo
  Tunni), Black Ops One (James Grieshaber and Eben Sorkin), Anton and Bowlby One SC and Holtwood One SC (Vernon Adams),
  Bungee (David Jonathan Ross), Alfa Slab One (JM Sole), Teko (Indian Type Foundry), Rye (Sorkin Type), Racing Sans
  One (Pablo Impallari and Rodrigo Fuenzalida), Russo One (Jovanny Lemonad), Squada One (Admix Designs), Lobster and
  Kaushan Script (Pablo Impallari), Staatliches (Brian LaRossa and Erica Carras), Saira Stencil One (Omnibus-Type)
  and Mr Dafoe (Sudtipos). Only the finished pictures are in the game, no font files. The high school names and logos
  are made up; the outfitter marks on their uniforms (Nike, adidas, Under Armour, New Balance, Jordan) belong to
  their owners.
- Installer by Fox Bros, from the [FCS mod](https://fcs-mod.online) project.
- Thanks to the RPCS3 team and the NCAA 14 modding community.
- NCAA Football 14 is (c) Electronic Arts. This is a free fan project, not affiliated with or endorsed by EA, the
  NCAA or any school or conference.
