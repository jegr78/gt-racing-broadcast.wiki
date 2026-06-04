# Director guide

You direct the show **from a browser** — no OBS, no software, just the Companion buttons.
You never touch the producer's PC. Several directors can take turns, and the producer can
also direct locally.

## Getting connected

1. Make sure Tailscale is running and you've accepted the producer's invite (they set this
   up — see [Set up the broadcast PC](Set-up-the-broadcast-PC)).
2. Open **`http://<producer-tailscale-ip>:8000/tablet`** in your browser. The producer
   gives you that address.
3. The buttons now drive the show. (When a button sends a relay command, Companion runs it
   on the producer's PC for you — so it works from anywhere.)

## What the buttons do

| Button group | What it does |
|---|---|
| **Scenes** | Switch the program: Stint (race), Splitscreen (handover), Interview, Standby |
| **Feeds A / B** | Choose which commentator feed is on air (and left/right in splitscreen) |
| **HUD / graphics** | Show or hide the overlay and the full-screen graphics |
| **Handover** | At a driver change, advance to the next commentator's feed |
| **Reload** | Re-pull the current feed (e.g. after a schedule fix) |
| **Interview combo** | One press: Interview scene + Discord audio up + feeds down |
| **Audio** | Mute / volume for the feeds and Discord |

Button internals and how they're built: [Companion](Companion).

## At a driver change

Every ~2 hours the commentator changes. Do this each time:

1. Cut to **Splitscreen** (covers the handover window).
2. Press **Handover** — the off-air feed moves to the next commentator.
3. Cut back to **Stint** on the new feed.

## Interviews (end of broadcast)

Interviews are over Discord voice. **Before** you cut to the Interview scene, confirm the
**producer has joined the Discord "Interviews" voice channel** — the audio comes from the
producer's local machine, so you can't join for them. Then switch to **Interview**, show
the lower-third, and manage mutes as guests speak.

---

New to the team? → [Who does what](Who-does-what). Something off? →
[If something goes wrong](If-something-goes-wrong).
