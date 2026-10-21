Up to four TACT devices can play one game together: one **host** and up to three devices that **join**
it. Each device plays for one team colour.

The devices talk to each other directly by a **long range radio link**: no Wi-Fi network is needed for
the game. Only the host runs a network, for the [phone remote](Phone-Remote).

<img src="images/connectivity.png" width="360" alt="Connectivity">

## 1. Before the first game

On every unit, once:
- **Settings → SYSTEM → Device name**: give each unit a name you'll recognise; that's what the others see.
- **Settings → SYSTEM → Squad key**: the same key on all your units. Only units with the same key can
  link ([Connecting](Connecting#squad-key)).

## 2. Link the devices

In **CONNECTIVITY → DEVICE LINK**:

- On one device choose **HOST**. **HOST A SESSION** asks for its own colour (and shows the squad key);
  tap **START HOSTING**. The host lists the devices that join, with their colours and battery. Tap a
  colour to change a device's team, or **✕** to remove a device that has gone.
- On the others choose **JOIN**. **JOIN A HOST** lists the devices hosting nearby with their signal.
  Pick a colour under **JOIN AS** (only the colours nobody has are offered, or **ANY**), then tap the
  host.

A session holds **4 devices**: the host and 3 more. A device that tries to join a full session is told
so (*Session full*). A host shown as **OTHER SQUAD KEY** belongs to someone else's units; **UPDATE NEEDED**
means it runs another version of TACT.

## 3. Set up and start a game (on the host)

1. Pick a game mode marked **SOLO / MULTI**, and set the **GAME DURATION**.
2. On **PLAYERS**, tap the devices that should play this game. The host always plays. Pick nobody for a
   solo game on the host; devices left out stay linked but aren't sent this game.
3. Finish the mode's setup. Everything is chosen on the host.
4. On **READY**, tap **SYNC** to send the setup to every device, then **START GAME**. Every device counts down to the same
   moment and starts together.

While linked, joined devices can't start games of their own: their GAME MODES screen is covered until
the host sends a game.

## At the end of a game

Each joined device reports its result to the host. The host shows **WAITING FOR RESULTS** until every
device has reported, then shows the combined result and saves it to Stats.

If a device can't reach the host (out of range, switched off), the host can choose
**END WITHOUT WAITING FOR DEVICES**; that device is shown as having no result.

## Range: devices relay for each other

The long range link reaches much further than Wi-Fi. If a device is still out of the host's reach, it
keeps in touch **through the other devices**: messages hop from device to device (up to 3 hops) until
they reach the host. Syncing, starting, playing and sending results all work this way, so devices can
be spread across a bigger field.

- The host gets an acknowledgement from every device it sends to, relayed or not.
- A device only passes a message on when the device it's for can't hear the sender well, so devices
  close together don't repeat each other.
- The [phone remote](Phone-Remote) only connects to the host. Devices that are relayed still show their
  live stats on it.

## Testing connections

On the host, **CONNECTIVITY → TEST LINKS** opens **TEST CONNECTIONS**: every linked device is pinged
every 5 seconds, showing how it's reached (**DIRECT**, **RELAY** with the number of hops, or
**NO LINK**), its response time, signal strength (the weakest hop, for a relayed device) and how many
pings it answered. Walk a device around
the field to find where it still reaches.

A linked device has **TEST LINKS** too: it pings the host, so whoever carries it sees its own link
(**HOST: name**) while walking the field. Both ends can run the test at the same time.

## Dropped connections

- In every multiplayer game, a yellow **NO LINK** warning appears at the top of the screen while a device
  can't reach the host (on the host: which device, or how many).
- A game carries on if a device loses the connection mid-game. Its result is sent once it's back.
- A device that drops out of the session **rejoins it by itself**, with the same colour, when it can
  reach the host again. The host keeps showing it (as *offline*) in the meantime.

## Battery: the radio rests when it isn't needed

To save battery, the host rests its radio in the menus, and turns it back on by itself when it's needed.

- **The host** turns it on when you pick a game mode, and keeps it on through the setup, the game and the
  results. In the menus it rests; the joined devices show that they're waiting for the host to set up a
  game.
- **Joined devices** stay listening for the host all the time.
- **On its own** (no session), a device only uses Wi-Fi on the CONNECTIVITY screens and when checking for
  updates.

## Leaving

- On the host: **CONNECTIVITY → END SESSION** ends the session for everyone.
- On a joined device: **CONNECTIVITY → DISCONNECT**.

## How each mode plays across devices

| Mode | Each device is… | Result |
|---|---|---|
| DETONATION | A bomb | Infiltrators win if any bomb detonates |
| DOMINATION | A control point with every team | Each team's time is added up across points |
| KING OF THE HILL | A hill with every team | Each team's points are added up |
| PASSCODE | A lock with its own code | How many codes were cracked |
| RESPAWN WAVES | A spawn point, all on the same waves | The wave each spawn point reached |
| SEQUENCE | A bomb (DISARM ONLY: each with its own random sequence) | Infiltrators win if any bomb detonates |
| SUPPLY DROP | A place where drops land, in turn | Each team's claimed drops are added up |
| TEAM DEATHMATCH | One team's respawn point | Last team standing, or fewest deaths |
| UNDERWORLD COMMANDOS | A terminal with its own random steps | How many devices completed the mission |
| VIP ESCORT | An extraction point (all, one at random, or moving) | The escort win if the VIP is extracted at the live point; otherwise the attackers |
