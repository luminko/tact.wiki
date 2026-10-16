> **In short:** link your TACT units over your own TACT network (protected by your **squad key**) or any
> Wi-Fi they can all reach, then host on one and join from the others. A phone joins the same network to
> become the remote.

## Two ways to connect

| | Your TACT network | Existing Wi-Fi |
|---|---|---|
| **What** | One TACT creates its own network, `TACT-<device name>` | The site's Wi-Fi, a phone hotspot or your home network |
| **Best for** | A field with no Wi-Fi | Where there is Wi-Fi, or to get updates and clearance over the internet |
| **Password** | Your **squad key** | That network's own password |
| **Internet** | None (games don't need it) | If the network has it |

Either way, every device in the game must be on the **same** network to start. Once a game is running,
devices that wander out of range carry on through the others ([Multiplayer](Multiplayer#out-of-wi-fi-range-devices-relay-for-each-other)).

## Squad key

Your **squad key** is the password of your TACT network: one password you choose, set to the same on
all your TACT units. Every owner has their own, so no other TACT (or anyone else) can join your network
without it.

- **Setting it:** the first time a unit creates a TACT network or joins one, it asks for the squad key.
  Choose 8 to 63 characters.
- **Changing it:** **Settings → SYSTEM → Squad key**. Change it on every unit, or they won't find each
  other's networks any more.
- **Seeing it:** while a unit runs its TACT network, **CONNECTIVITY** shows the key, for joining a phone.
- **Forgotten it?** Set a new one in Settings on every unit: there's nothing to recover.

## Setting up a squad of units

Once per unit:
1. **Settings → Device name**: give each unit its own name (the network and the host's lists use it).
2. **Settings → Squad key**: the same key on every unit.

At the field:
1. On the unit that will host: **CONNECTIVITY → CREATE NETWORK**, then **HOST**.
2. On each other unit: **CONNECTIVITY → JOIN WI-FI**, pick `TACT-<host's name>` (it joins with your
   squad key), then **JOIN** and pick the host.
3. The host lists every linked unit with its colour and battery. Set up the game on the host
   ([Multiplayer](Multiplayer)).

With existing Wi-Fi instead, join every unit to that network (**JOIN WI-FI**, its password), then **HOST**
on one and **JOIN** on the others.

## Connecting a phone

The phone remote ([Phone remote](Phone-Remote)) only talks to the host:
1. Join the phone to the host's network: your TACT network (password: your squad key) or the same
   existing Wi-Fi.
2. Open the address shown on the host's CONNECTIVITY screen and enter its **PIN**. The PIN is new every
   session.

## Range and testing

- Out of the network's range, linked devices relay messages for each other.
- **CONNECTIVITY → TEST LINKS** on the host shows how each device is reached, its signal and response
  time; on a linked device, its own link to the host ([Multiplayer](Multiplayer#testing-connections)).

## If something won't connect

| You see | What to do |
|---|---|
| **Couldn't join** on a `TACT-` network | The squad keys don't match: set the same key on both units |
| **Network full** | A TACT network takes the linked devices and one phone: disconnect something |
| **UPDATE NEEDED** next to a device on the host | It runs another version of TACT: update it ([Updating](Updating)) |
| **No networks found** | Press **SCAN** again; move closer to the host |
| A unit doesn't appear under **JOIN** | Check it's on the same network as the host |
