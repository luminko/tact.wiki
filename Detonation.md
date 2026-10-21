> **In short:** The device is the bomb. Infiltrators hold to arm it; Response hold to disarm it before the fuse burns out. Boom: Infiltrators win. Disarmed, or never armed: Response win.

The device is the bomb. The **Infiltrators** try to arm it and make sure it goes off; the **Response**
team tries to disarm it before the fuse runs out.

## Setup

<img src="images/detonation-setup-bomb.png" width="360" alt="The bomb"> <img src="images/detonation-setup-holds.png" width="360" alt="Hold times"> <img src="images/detonation-setup-fuse.png" width="360" alt="Fuse">

1. **GAME DURATION**
2. **PLAYERS** (when hosting with devices joined)
3. **THE BOMB**: tap a scenario to choose it
   - **ARM & DISARM**: the bomb starts safe. Infiltrators must arm it, then the fuse starts.
   - **DISARM ONLY**: the bomb starts armed and goes off when the game time runs out. Response must
     disarm it before then.
4. **HOLD TIMES**: *time to arm* and *time to disarm*, side by side, in minutes and seconds (1 second to 4 minutes each). DISARM ONLY
   only asks for the disarm time.
5. **FUSE**: time from armed to detonation, 0:10 to 5:00 in steps of 5 seconds (ARM & DISARM only).
6. **READY**

The hold times and fuse are remembered for the next game, even after the device is switched off.

## Playing

<img src="images/detonation-game-safe.png" width="360" alt="Bomb safe"> <img src="images/detonation-game-armed.png" width="360" alt="Bomb armed">

The screen shows the game clock, the bomb's state (BOMB SAFE / BOMB ARMED), the fuse counting down once
armed, and one big button.

- **Hold the button** for the arm time to arm the bomb, or for the disarm time to disarm it. The time
  still to hold is shown to the millisecond.
- **Letting go early** doesn't reset the progress straight away: it drains back at half speed. Holding
  again carries on from what's left. So 2 seconds of arming takes 4 seconds to drain away completely.
- Once disarmed, the bomb can't be armed again.

Sounds (Game sound effects): *bomb planted* when armed, *bomb defused* when disarmed, and a detonation
when the fuse runs out.

## Winning

| Outcome | Winner |
|---|---|
| The bomb detonates | Infiltrators |
| The bomb is disarmed | Response |
| Time runs out and the bomb was never armed | Response |

**Overtime.** If the game time runs out while the Infiltrators are holding the button to arm, the game
goes into overtime: the clock turns yellow and shows OVERTIME, and play carries on until the bomb is armed
or the arming progress drains back to zero.

Once the bomb is armed, the game clock no longer ends the game: it goes on until the bomb is disarmed or
the fuse runs out, even past 00:00.

## Multiplayer

Every linked device is a bomb, all with the same settings. **If any bomb detonates, the Infiltrators
win.** The host's result screen shows each bomb's outcome and timings.

## Stats

Infiltrator and Response wins, bombs armed, disarmed and detonated, the quickest arm, and the quickest
disarm after arming.
