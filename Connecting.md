> **In short:** set the same **squad key** on all your units, then **HOST** on one and **JOIN** on the
> others. The units link by radio, with no Wi-Fi needed. A phone joins the host's network to become the
> remote.

## How units connect

| | Linking units | The phone remote | Updates and clearance |
|---|---|---|---|
| **How** | Long range radio, unit to unit | The host's own network, `TACT-<device name>`, or a Wi-Fi the host has joined | Any Wi-Fi with internet |
| **Needs** | The same squad key | Your squad key (as the network password) | That network's password |

Linked units don't use Wi-Fi at all, so a game works on a field with no Wi-Fi. Units out of the host's
reach carry on through the others ([Multiplayer](Multiplayer#range-devices-relay-for-each-other)).

## Squad key

Your **squad key** is one password you choose, set to the same on all your TACT units. Only units with
the same key can link to each other, and it's the password of your host's own network for the phone.
Every owner has their own, so no other TACT (or anyone else) can join your games without it.

- **Setting it:** the first time a unit hosts or joins, it asks for the squad key. Choose 8 to 63
  characters. **HOST A SESSION** shows it before hosting, with **CHANGE**.
- **Changing it:** **Settings → SYSTEM → Squad key**. Change it on every unit, or they won't find each
  other any more.
- **Seeing it:** while a unit runs its TACT network, **CONNECTIVITY** shows the key, for joining a phone.
- **Forgotten it?** Set a new one in Settings on every unit: there's nothing to recover.

## Setting up a squad of units

Once per unit:
1. **Settings → Device name**: give each unit its own name (the host's lists use it).
2. **Settings → Squad key**: the same key on every unit.

At the field:
1. On the unit that will host: **CONNECTIVITY → HOST**, pick its colour, **START HOSTING**.
2. On each other unit: **CONNECTIVITY → JOIN**, pick a colour under **JOIN AS**, then tap the host.
3. The host lists every linked unit with its colour and battery. Set up the game on the host
   ([Multiplayer](Multiplayer)).

## Connecting a phone

The phone remote ([Phone remote](Phone-Remote)) only talks to the host:
1. On the host, tap **PHONE QR** and scan the codes with the phone's camera: the first joins the host's
   network, the second opens the remote.
2. Or by hand: join the phone to the host's network (your TACT network, password: your squad key, or the
   Wi-Fi the host has joined), open the address shown on the host's CONNECTIVITY screen and enter its
   **PIN**.

Up to 6 more phones can watch as viewers ([Phone remote](Phone-Remote#viewers)).

## Range and testing

- Out of the host's reach, linked units relay messages for each other.
- **CONNECTIVITY → TEST LINKS** on the host shows how each device is reached, its signal and response
  time; on a linked device, its own link to the host ([Multiplayer](Multiplayer#testing-connections)).

## If something won't connect

| You see | What to do |
|---|---|
| **OTHER SQUAD KEY** next to a host | The squad keys don't match: set the same key on both units |
| **Session full** | A session takes 4 units: the host and 3 more |
| **UPDATE NEEDED** next to a device or host | It runs another version of TACT: update both ([Updating](Updating)) |
| A unit doesn't appear under **JOIN** | Check the host is hosting, and move closer to it |
| The phone can't join the host's network | Check the password is your squad key; a TACT network takes up to 7 phones |
