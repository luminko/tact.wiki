Versions are `major.minor.patch`: the minor number goes up for new features, the patch number for fixes
and interface changes. Published versions are on the
[GitHub Releases page](https://github.com/luminko/tact/releases); see [Updating](Updating).

## 1.10 — Improved range

### 1.10.0
- **Improved range.** Linked devices now talk to each other directly by a long range radio link,
  instead of over Wi-Fi. Joined devices don't need a Wi-Fi network at all: just **JOIN** and pick the
  host. Only the host runs a network, for the phone remote. Devices still relay for each other when one
  is out of reach. See [Multiplayer](Multiplayer).
- **All devices in a game must be on 1.10.0.** A device on an older version shows **UPDATE NEEDED**.
- **New game mode: VIP ESCORT.** Get the VIP to the extraction point; the extraction can be open,
  hidden until later, or on the move. Works without an NFC reader too. See [VIP Escort](VIP-Escort).
- **Game mode folders**: CONTROL POINT (DOMINATION, KING OF THE HILL), DEFUSAL (DETONATION, PASSCODE,
  SEQUENCE) and RESPAWN (TEAM DEATHMATCH, RESPAWN WAVES). See [Game modes](Game-Modes).
- **HOST A SESSION**: choose the host's own colour and check the squad key before hosting. Joining
  devices are only offered the colours nobody has taken.
- **Phone remote**: **PHONE QR** on the host to connect a phone by scanning, and up to 6 **viewers**
  who watch the game alongside the phone running it. See [Phone remote](Phone-Remote).
- **New phone remote.** Instead of a copy of the host's screen, the phone has its own page: pick a game
  mode, set every option, choose the players and team colours, SYNC and START (with the start countdown),
  END GAME, and see the results table. The host's screen follows what the phone sets. The phone counts
  down with the devices, and shows PASSCODE's codes during the game. RESPAWN WAVES shows how often
  players respawn.
- DETONATION: the hold times go up to 4 minutes, and they and the fuse are set in minutes and seconds.
  SEQUENCE's fuse too.
- **NFC tags**: register tags for the modes played with them (Settings → GAME → NFC tags, or REGISTER in
  a mode's setup). **AUTO** writes each blank tag as it's put on the reader. See [NFC tags](NFC-Tags).
- SUPPLY DROP: a team tag on the reader claims a drop too.
- **TEST LINKS on linked devices**: each device can test its own link to the host.
- The touch screen and NFC reader recover by themselves if they stop answering, and a busy moment no
  longer counts as the controller disconnecting. ABOUT counts these under Connection faults.
- **Squad key**: your units' link and TACT network are protected by a key you choose, the same on all
  your units (Settings → Squad key), instead of one password shared by every TACT.
- **Battery on the host**: CONNECTIVITY, READY and the phone remote show each linked device's battery,
  amber when low and red when nearly empty.
- The battery percentage reaches 0% when TACT switches itself off to protect the battery.
- Wi-Fi follows UK channel and power rules.
- Fixes for SUPPLY DROP and UNDERWORLD COMMANDOS, and minor UI improvements.

## 1.6 — Mesh network

### 1.6.0
- **Devices relay for each other.** A device out of the Wi-Fi network's range keeps playing: its messages
  hop through the other devices to the host and back. Syncing, starting, playing and results all work
  this way, and the host gets an acknowledgement from every device. See [Multiplayer](Multiplayer).
- **TEST CONNECTIONS** (CONNECTIVITY → TEST LINKS on the host): every device pinged every 5 seconds,
  showing WI-FI, RELAY or NO LINK, response time, signal and answers.
- A yellow **NO LINK** warning in every multiplayer game while a device can't reach the host.
- **New CLASSIFIED mission: SUPPLY DROP.** Drops land at random across the devices with a siren; hold your
  team's colour to claim one before it's gone, with overtime if a hold is still going. Its own stats and
  live stats on the phone remote. See [Supply Drop](Supply-Drop).
- **INFO** on GAME MODES: a short summary of every mode (or the controller's extra button). Tapping the
  selected tile again opens it.
- **COMING SOON**: DATA HEIST, DEAD DROP, INTEL SWEEP and VIP ESCORT, listed last in their own colour.
- **Battery**: warnings at 10% and 5%, and when the battery is empty TACT shows BATTERY EMPTY and turns
  itself off to protect it. See [Charging](Charging).
- **The keyboard works with the controller** (device name, Wi-Fi passwords): the stick moves over the
  keys, confirm types, back deletes and extra jumps to ✓.
- JOIN WI-FI no longer says "No networks found" while TACT is still trying the last network it joined.
- ABOUT shows the device's **serial number**.
- Phone remote: a **stats only** mode, leaving more of the network for the devices.
- Devices linked to a host can no longer open GAME MODES.
- NUMBER OF TEAMS shows the team colours.
- PASSCODE: with the controller, right from the last digit of the code goes to CONFIRM.
- Long messages wrap instead of being cut off; READY shows the start countdown in its status line.
- Minor UI improvements and fixes.

## 1.5 — Controller

### 1.5.1
- **More reliable multiplayer.** Linked devices reconnect on their own if they drop out, and the status bar
  shows RECONNECTING while they do. A device that fails to sync is retried automatically until the game
  starts.
- If the host leaves after syncing a game, the linked devices cancel it too.
- The READY screen shows each device in its own colour, and a device's tick clears when the game settings
  change.
- TEAM COLOURS: NEXT is selected straight away, and when there are as many teams as devices, each team uses
  its device's colour.
- STATS: team colour names now match the colours shown.
- PASSCODE: choosing RANDOM codes for several devices no longer jumps back to the home screen.
- The battery level shows 100% when fully charged.
- Fixed a crash on linked devices at the end of some games.
- Minor UI improvements and fixes.

### 1.5.0
- **Full controller support.** Every menu, setup screen and game can be played with an optional handheld
  controller: the stick moves a highlight, a button confirms. See [Controller](Controller).
- **Settings → CONTROLLER:** choose what each button does (confirm, back, home or extra) and its colour, to
  match your controller.
- **Team colours follow your buttons.** A new TEAM COLOURS step picks which colours play; every team mode
  remembers them.
- STATS → SESSIONS shows each session's game time.
- Minor UI improvements and fixes.

## 1.4 — Underworld Commandos

### 1.4.0
- **New CLASSIFIED mission: UNDERWORLD COMMANDOS.** Bring a terminal back online in 1–5 random
  minigames before the clock runs out. Solo or multiplayer, with its own stats and live stats on the
  phone remote. See [Underworld Commandos](Underworld-Commandos).
- **Clearance codes**: CLASSIFIED missions are played with a clearance code. Register your device and
  enter the code at [my.tactgames.co.uk](https://my.tactgames.co.uk), then sync the device. See
  [Clearance](Clearance).
- **Flip screen** (Settings → SYSTEM) turns the picture and touch upside down. The screen is now the
  other way up by default: if yours is upside down after updating, turn Flip screen on.
- Minor UI improvements.

## 1.3 — Phone remote improvements

### 1.3.0
- Game mode tiles no longer say SOLO / MULTI: every mode can be played either way.
- Phone remote: more reliable on iPhones, and one phone at a time can be the remote.
- A device trying to join a full session (4 devices) is now told so clearly.

## 1.2 — Phone remote

### 1.2.0
- New: **Phone remote**. While a device is hosting, open the address shown in CONNECTIVITY in a phone's
  browser (on the same Wi-Fi) and enter the 4-digit PIN. See [Phone remote](Phone-Remote).
  - A live copy of the host's screen: tap, hold or swipe it to use the host from the phone (set up,
    start and end games).
  - Every linked device's live state and score. Tap a device for its live stats for the game mode being
    played.
  - The PIN is new every time hosting starts and after each phone signs in. After 5 wrong tries, wait 30
    seconds.
  - **DISCONNECT** goes back to the PIN screen; a dropped connection reconnects by itself.
- While a phone is connected, and for 10 minutes after, the host keeps its Wi-Fi on.

## 1.1 — SEQUENCE

### 1.1.0
- New game mode: **SEQUENCE**, solo or multiplayer. It plays like DETONATION, but the bomb is armed
  and disarmed with a sequence of arrows instead of holding a button. Use the on-screen arrows, or the
  stick on a joystick controller.
  - **ARM & DISARM**: the Infiltrators make up a sequence of up to 10 arrows, then enter it again to
    confirm and arm the bomb. Response must enter it to disarm.
  - **DISARM ONLY**: each device makes up its own random sequence of 4–10 arrows.
  - A wrong arrow flashes the sequence and starts it again.
  - SEQUENCE has its own stats.
- **DETONATION overtime**: if time runs out while the Infiltrators are holding to arm, play carries on
  until the bomb is armed or the progress drains back to zero. The clock turns yellow and shows
  OVERTIME.
- **Longer battery life**: Wi-Fi switches off whenever it isn't needed and back on by itself when it
  is. Joined devices stay connected. The host connects when you pick a game mode, and stays connected
  through the game and results. The Wi-Fi icon turns grey while Wi-Fi is off.
- TACT remembers the last Wi-Fi network it joined and reconnects to it when you check for updates.
- **UPDATE NOW** on the countdown before an update installs.
- Settings → SYSTEM is split into **DEVICE** and **DATA** sections.
- STATS: **MOST PLAYED** shows the game mode's icon.
- Fixed: on a game mode's stats page, the INFILTRATOR WINS and RESPONSE WINS labels overlapped.

## 1.0 — Over-the-air updates

### 1.0.4
- Minor improvements to the update process.

### 1.0.3
- Minor UI updates.

### 1.0.2
- The battery percentage is no longer shown at the top of the screen, only the battery icon. The percentage is on
  **About**.
- **SEQUENCE** appears in Game modes as a placeholder for a future mode (coming soon). Coming-soon modes are always
  listed last.
- Game modes scroll when there are more than two rows, with a scroll bar so you can see there's more below.
- Saved Wi-Fi networks are listed first (A–Z), then the others by signal strength.
- Fixed: joining a saved Wi-Fi network restarted the device.

### 1.0.0
- **Check for updates** (Settings → SYSTEM, and About): TACT can update itself over Wi-Fi from the
  GitHub Releases page. See [Updating](Updating).
- About shows when TACT was last updated, and a QR code to the GitHub page with every version, including
  previous ones.
- Settings, saved Wi-Fi networks and stats are kept. This version is installed over USB; later versions can be
  installed over the air.

## 0.10 — RESPAWN WAVES

### 0.10.5
- Wi-Fi passwords can be saved: leave **SAVE** ticked when entering one, and that network joins without
  asking next time. Press and hold a saved network to forget it.
- About shows the battery percentage next to its voltage.

### 0.10.4
- Fixed: the device count beside NEXT on the PLAYERS step (multiplayer) could be hidden.

### 0.10.3
- Fixed: the hint beside NEXT on setup screens (MIN : SEC, 0 = INSTANT TAP, STEPS OF 5 SECONDS...) never showed.

### 0.10.1–0.10.2
- RESPAWN WAVES: clearer text on the respawns screen (EVERY 06:00, START IS WAVE 1).

### 0.10.0
- New mode: **RESPAWN WAVES** — the device sits at a spawn point and releases players in timed waves
  (game time ÷ number of respawns). Made for zombie infection games. Works solo or across linked spawn
  points, which stay in step without a connection during the game.
- Stats for the new mode. Existing all-time stats are carried over.

## 0.9 — Sounds

### 0.9.4–0.9.5
- Behind-the-scenes improvements for the documentation.

### 0.9.3
- The location beep has a new sound, and is now a single **Location beep** volume slider (OFF turns it
  off) instead of a switch, a TEST button and a separate volume.

### 0.9.2
- DETONATION: a detonation sound plays when the fuse runs out.

### 0.9.1
- DOMINATION: a sound plays every time a team captures the point.

### 0.9.0
- Game sound effects:
  - PASSCODE: *denied* on a wrong code.
  - DETONATION: *bomb planted* when armed, *bomb defused* when disarmed.
  - KING OF THE HILL: a ping for every point.
  - TEAM DEATHMATCH: a ping for every respawn.
- Fixed: the SOUNDS settings tab couldn't be scrolled.

## 0.8 — DETONATION, KING OF THE HILL and multiplayer for every mode

### 0.8.7
- New **SOUNDS** settings tab, between SYSTEM and GAME, with volume sliders for System sounds, Game
  announcer sounds and Game sound effects. The Sound switch became the System sounds slider.
- Location beep settings moved to SOUNDS.

### 0.8.6
- Beep volume is a slider, above Location beep.

### 0.8.5
- Beep volume setting.
- Settings split into **SYSTEM** and **GAME** tabs.

### 0.8.4
- Speaker support.
- **Location beep**: the device beeps at a set interval during games and on the result screen, so it can
  be found on the field.

### 0.8.3
- DETONATION: letting go of the button drains the progress at half speed instead of resetting it;
  holding again carries on. The time left to hold is shown to the millisecond.

### 0.8.2
- DETONATION: seconds to arm and seconds to disarm on one screen. Bomb times are remembered for the next
  game, even after switching off.

### 0.8.1
- DETONATION has a bomb icon and roomier setup screens.
- Game modes are listed alphabetically. Press and hold a mode to make it a favourite: favourites come
  first, with a star.

### 0.8.0
- New mode: **DETONATION** — arm or disarm the bomb before the fuse runs out; ARM & DISARM or
  DISARM ONLY; Infiltrators vs Response.
- New mode: **KING OF THE HILL** — touch your team's colour to score; most points wins.
- **DOMINATION** and **PASSCODE** can be played in multiplayer (PASSCODE with a separate code, or a
  random one, for each device).
- Every mode's setup starts with **GAME DURATION**.
- Multiplayer: the host waits for every device's result, with *End without waiting for devices*.
- Devices that lose the connection rejoin the same session when it's back.
- CONNECTIVITY: **END SESSION** on the host, **DISCONNECT FROM SESSION** on joined devices.
- Stats cover the new modes. Stats from earlier versions are cleared.

## 0.7 — Multiplayer and stats

### 0.7.9
- Press and hold to clear the stats of a game mode, a session or a single game.

### 0.7.8
- STATS SUMMARY has cards per game mode that open that mode's stats. Longest game removed from the
  summary.

### 0.7.7
- STATS has two tabs, SUMMARY and SESSIONS. Sessions show the winning team. PASSCODE records the
  quickest time.

### 0.7.6
- STATS SUMMARY, **CLEAR ALL**, and a *Stats sessions kept* setting. More room for stats.

### 0.7.5
- Stats summary and a view of each game.

### 0.7.4
- New **STATS** menu: games recorded per power-on session.
- Multiplayer games start at the same moment on every device.

### 0.7.3
- Fixed: a device dropped from a game stayed on the waiting screen.

### 0.7.2
- Game mode tiles say SOLO or SOLO / MULTI. When hosting, the host picks which devices play on a new
  **PLAYERS** step (none = a solo game), and can still play solo modes.

### 0.7.1
- Renamed to **TACT** (Tactical Arena Control Tool).

### 0.7.0
- Multiplayer **TEAM DEATHMATCH** across linked devices: team colours, synced start, combined results.

## 0.6 — Connectivity

### 0.6.1
- Interface fixes for the device link.

### 0.6.0
- New **CONNECTIVITY** menu: join a Wi-Fi network or create one, and host or join other devices.
- Device name setting.

## 0.5 — TEAM DEATHMATCH

### 0.5.2
- Game modes shown as one row of tall tiles.

### 0.5.1
- The UNLIMITED LIVES tick box moved onto the lives screen.

### 0.5.0
- New mode: **TEAM DEATHMATCH** — respawn tickets per team, UNDO, elimination.

## 0.4 — Controller

### 0.4.0
- Support for an optional handheld controller.

## 0.3 — DOMINATION

### 0.3.0
- New mode: **DOMINATION** — hold your team's tile to capture the point; the longest hold wins.

## 0.2 — PASSCODE

### 0.2.3
- Charging icon in the status bar. The DEFUSE mode renamed **PASSCODE**.

### 0.2.2
- The penalty countdown is centred.

### 0.2.1
- Default game time setting; keypad layout and battery display fixes.

### 0.2.0
- First game mode: **PASSCODE** — enter the code before time runs out, with a lock-out for wrong codes.
- Game start countdown setting.

## 0.1 — First version

### 0.1.1
- Interface clean-up and an About screen credit.

### 0.1.0
- First version: start-up screen, main menu, settings and About.
