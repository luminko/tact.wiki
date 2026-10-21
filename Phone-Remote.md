Run the game from your phone. While a TACT device is **hosting**, any phone on the same Wi-Fi can open a
web page to pick a game mode, set it up, start it, end it and see the results, and to watch every linked
device's live state and stats. No app to install: it works in the phone's browser.

The phone sends the host short commands, and the host tells it what's set up, so it hardly uses the
network: the devices' own links come first.

<img src="images/remote-setup.png" width="300" alt="Setting up a game on the phone remote">

## Connecting

<img src="images/remote-connectivity.png" width="360" alt="CONNECTIVITY: the phone remote's address and PIN"> <img src="images/remote-pin.png" width="220" alt="Entering the PIN">

1. On the host, open **CONNECTIVITY** and choose **HOST** (see [Multiplayer](Multiplayer)). The device
   link card shows **PHONE REMOTE**, a **PIN**, a **VIEW** code for viewers, and the address to open, for
   example `http://192.168.4.1`. Hosting creates the host's own network if it isn't on one.
2. Join the phone to the **same Wi-Fi** as the host:
   - the host's own network (`TACT-<device name>`, password: your squad key, shown on the host's CONNECTIVITY screen), or
   - the same home network or hotspot the host has joined.

   On the host's own network, Android may say it has no internet: choose to stay connected.
3. Type the address into the phone's browser, including `http://`.
4. Enter the **PIN**.

**PHONE QR** (on the host's CONNECTIVITY screen) is quicker: scan the first code to join the host's own
network, then the second to open the remote, signed in.

One phone can be the remote at a time. Others are told another phone is already the remote, until it
chooses **DISCONNECT** (or has been gone for a minute). Phones don't count towards the session's
4 devices.

## Viewers

Up to **6 more phones** can watch the game as **viewers**: the same page, live state and stats, without
the buttons. Viewers sign in with the **VIEW** code shown on the host's CONNECTIVITY screen, which works
for the whole session, or by scanning **FOR VIEWERS** on PHONE QR. On the remote, **ADD VIEWERS** shows
the codes to scan from the phone.

The PIN is new every time hosting starts, and changes again after each phone signs in: each PIN works
once. After 5 wrong tries, the page waits 30 seconds before taking another.

On a home network the address is given by your router and may change from day to day. To keep it the
same, reserve an address for the device in your router's settings (often called *DHCP reservation*).

## Game modes

<img src="images/remote-modes.png" width="300" alt="GAME MODES on the phone remote">

The phone lists the game modes as the host's GAME MODES screen does, favourites first. Tap one to read
what it is, then **SET UP** to open it. CLASSIFIED missions without clearance and COMING SOON modes can
be read about but not opened ([Clearance](Clearance)).

## Setting up

The setup is one page on the phone: every option of the mode, as on the device's own setup steps.
Use **−** and **+** (hold to go faster), or tap a choice. Whatever you change, the host shows that mode's
**READY** screen with the new setup, so anyone at the host can see what's been set.

- **GAME DURATION** in minutes and seconds, and the mode's own options (lives, fuse, capture time...).
- **TEAM COLOURS**: tap the colours in team order, as on the device. With as many teams as playing
  devices, each team is a device's own colour.
- **PLAYERS** (when devices are linked): tap a device to put it in the game or leave it out. With nobody
  picked, it's a solo game on the host.
- **PASSCODE**: type each code, or tap ⇅ for a random one (**RANDOM ALL** for every device's).
- **DATA HEIST**: each device's role (DOWNLOAD, UPLOAD or NOT PLAYING), and the drive codes and PINs to
  write on the drives.

If the setup can't be played as it is (for example SUPPLY DROP's drops don't fit in the game), the phone
says why and the host stays on the setup's first step until it's fixed.

Registering NFC tags, DATA HEIST's practice hacks, Settings, Wi-Fi and CONNECTIVITY stay on the device.

## Ready and start

<img src="images/remote-ready.png" width="300" alt="READY on the phone remote">

**READY** shows every playing device and whether it has the setup: ✓ synced, ↻ on its way, ✕ failed,
– not yet (or the setup changed since).

- **START COUNTDOWN**: the seconds before the game starts. It's also the device's own default
  (**Settings → GAME → Game start countdown**), so it stays for the next game.
- **SYNC** sends the setup to every playing device (multiplayer).
- **START GAME** starts the countdown on the host and every device together. The phone counts down to
  the same moment.

## During the game

The phone shows **GAME ON** and the live stats in **DEVICES**. PASSCODE shows every device's code, and
DATA HEIST the drive codes and PINs, in case they're forgotten.

**END GAME** stops the game on the host. In a multiplayer game it ends on every device and the results
come in, as the host's own ✕ → ABORT does.

## Results

<img src="images/remote-results.png" width="300" alt="Results on the phone remote">

The phone shows the same standings as the host's results screen: who won, and each team's or device's
line. While results are still coming in, **END WITHOUT WAITING FOR DEVICES** stops waiting. Then
**PLAY AGAIN** goes back to READY with the same setup, and **GAME MODES** to the list.

## Live stats

**DEVICES** lists the host and every linked device, with its team colour, whether it's online, its
battery, and a one-line summary of its game (time left and score). Tap a device to open its live stats,
updated every second:

| Mode | Live stats |
|---|---|
| DETONATION | Bomb state, armed at, fuse left, arming or disarming progress, overtime |
| DOMINATION | Who holds the point and for how long, time held and captures per team, a capture in progress |
| KING OF THE HILL | Points and points per minute per team, who leads |
| PASSCODE | Code length, wrong codes, penalty time left |
| RESPAWN WAVES | Current wave, time to the next wave, wave interval |
| SEQUENCE | Bomb state, sequence length, armed at, fuse left, arrows entered, wrong arrows |
| SUPPLY DROP | Drop open or standby, time left, drops so far, drops claimed here |
| TEAM DEATHMATCH | Deaths, lives left, spawn rate and last respawn per team |
| UNDERWORLD COMMANDOS | Current step and its objective, time on this step, each finished step's time |

Team stats are shown side by side, one column per team. When a device's game ends, it shows how it
finished.

## Disconnecting and reconnecting

- If the connection drops (out of range, or the phone's screen locked), the page reconnects by itself.
- **DISCONNECT** (top right) stops that and goes back to the PIN screen.

While a phone is connected, and for 10 minutes after, the host keeps its Wi-Fi on so the phone can come
back (see the battery note in [Multiplayer](Multiplayer)).
