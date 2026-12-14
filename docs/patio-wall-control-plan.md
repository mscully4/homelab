# Plan: patio wall control for lights and fan

Status: in progress. The Kasa switch is out and the patio line is always
powered (2026-12-04); Shelly and rocker not bought yet.

## Progress

- **2026-12-04:** Kasa HS200 "Outdoor Lights" switch physically removed and
  the patio line left always powered. The switch and its entities were
  deleted from Home Assistant, and the outdoor lights automation no longer
  references it (sunset turns on Front Lights and the patio bulbs directly).
  Until the Shelly and rocker go in, there's no wall control for the patio;
  it's controlled from the phone and the automation.

## Goal

Replace the Kasa "Outdoor Lights" wall switch with a control that turns the
patio lights and the (not yet installed) patio fan on and off separately,
while keeping both controllable from the phone through Home Assistant.

## Where things stand

- The two patio bulbs (`light.patio_light_1`, `light.patio_light_2`, TP-Link
  KL125) are powered through the Kasa HS200 "Outdoor Lights" switch
  (`switch.outdoor_lights`). If that switch is off, the bulbs lose power and
  drop out of Home Assistant.
- The fan will go on the same line as the patio lights.
- The outdoor lights automation (`outdoor_lights_off_11pm`) works around this:
  at sunset it turns the switch on as a safety net, then turns the bulbs on;
  at 11 PM it turns the bulbs off and leaves the switch on.
- The HS200 is on firmware 1.4.0 and only works in Home Assistant through the
  TPAP patch (see the TPAP note at the end).

## Design

Keep the patio line **powered all the time**, and move the wall control off
the power path:

- The line feeding the patio lights and fan is made always-hot. Nothing on
  the wall can cut it, so the bulbs and the fan stay reachable.
- A **Shelly i4 Gen3** in the switch box reads button presses. It has no
  relay and switches nothing; it only reports presses to Home Assistant over
  Wi-Fi, locally.
- A **Leviton 5657** momentary rocker on the wall is the button. It springs
  back to center: pressing the top closes one contact, pressing the bottom
  closes the other. Each contact goes to one i4 input, so one rocker gives two
  buttons in the existing single-gang box.
- Home Assistant maps the presses to the bulbs and the fan. The phone keeps
  working through the HA app, and both stay in sync because they control the
  same entities.

Why this over the alternatives looked at:

- **Zooz ZEN32 (Z-Wave):** more buttons in one device, but needs a Z-Wave USB
  stick and a Z-Wave JS container on the server. Wi-Fi was preferred.
- **Tapo S200D button + hub:** one button plus a dial, and it adds another
  TP-Link hub with TP-Link firmware updates, the thing that broke four
  devices in November 2026.
- **Lutron Pico:** very reliable, but needs the Lutron Caseta bridge.

## Parts

| Part | Notes |
|---|---|
| Shelly i4 Gen3 | Wi-Fi input module with 4 inputs (2 used). Needs line and neutral; the box has a neutral. |
| Leviton 5657, 120/277 V | Decora Plus, single-pole double-throw, center-off momentary rocker. Get the **120/277 V** version, not the 24 V one. Colors: 5657-2W white, -2I ivory, -2GY gray, -2E black. |
| Decora wall plate | The existing one should fit; same opening. |
| Patio fan | Not chosen yet. See [Fan requirements](#fan-requirements). |

## Wiring (for the electrician)

> Always-hot line to the patio lights and fan, plus a Shelly i4 Gen3 behind
> a Leviton 5657 momentary rocker.

1. Remove the Kasa HS200. Join line to the load (patio lights and fan) so the
   load is always powered.
2. Shelly i4 Gen3: line to L, neutral to N.
3. Leviton 5657: common terminal to line; the two switched terminals to the
   i4's SW1 (top press) and SW2 (bottom press).
4. Ground the rocker as usual.

The electrician should follow Shelly's current i4 Gen3 wiring diagram and the
5657's terminal markings. The steps above are the intent, not a substitute
for those.

## Shelly setup

1. Join the i4 to Wi-Fi with the Shelly app or its local web page, then give
   it a DHCP reservation on the GFiber router so its IP doesn't move.
2. Set inputs 1 and 2 to **button** (momentary) mode, not switch mode.
   Switch mode loses double-press and long-press.
3. Leave firmware updates manual. Update from Home Assistant when ready, not
   automatically.
4. Shelly cloud is optional; Home Assistant talks to the i4 locally either way.

## Home Assistant setup

1. Add the device through the built-in **Shelly** integration (it's usually
   discovered on its own). No extra containers or radios are needed.
2. The i4 exposes each input's presses as events (single, double and long
   press; the exact event names are listed on the device page). Put the i4 in
   the **Backyard** area.
3. Build the automations below on those events.
4. Add a **Patio** card to the dashboard with the two bulbs and the fan.

### Button mapping

| Rocker | Single press | Double press | Long press |
|---|---|---|---|
| Top (SW1) | Patio lights on/off | Full brightness, warm white | Dim to 30% |
| Bottom (SW2) | Fan on/off | Fan speed up | Fan speed down |

Notes:

- "Lights" means both patio bulbs together, as a light group
  (`light.patio_lights`) so one entity drives both.
- A long press fires once when the hold is recognized. Smooth
  dim-while-holding needs the button-down and button-up events plus a
  repeat loop. Start with a fixed "dim to 30%" and only build the loop if
  it's missed.

### Automation changes

Done on 2026-12-04, when the Kasa switch was removed:

- ~~Remove the sunset safety-net step that turns on `switch.outdoor_lights`,
  and the 30-second wait after it.~~ Sunset now just turns on Front Lights
  and the patio bulbs.
- ~~Delete the `switch.outdoor_lights` device and entities from Home
  Assistant.~~

Still to do after the Shelly goes in: 11 PM keeps turning off the patio
lights; add "fan off" there too if wanted. Changes go through a PR to the
homelab repo like the other automations.

## Fan requirements

The fan has to be controllable from Home Assistant, or the fan button has
nothing to drive. Before buying, confirm:

- It has a Home Assistant integration, ideally local (no cloud round-trip).
  An app-only or remote-only fan won't work.
- It supports on/off and speed control through that integration.
- It's fine with being permanently powered. Smart fans are meant to be, and
  this design never cuts power to it.

Send the model to check before ordering.

## Rollout

1. Pick and check the fan.
2. Buy the Shelly i4 Gen3 and the Leviton 5657.
3. Install (electrician or DIY): always-hot line, i4, rocker.
4. Pair the i4, set button mode, add the DHCP reservation.
5. Create the light group, the button automations and the dashboard card;
   update the sunset/11 PM automation; open a PR.
6. Test each press. (The Kasa switch is already removed from Home
   Assistant.)
7. Install the fan and wire up the fan button.

## Open questions

- Which fan?
- Is the top-for-lights / bottom-for-fan rocker clear enough, or is a
  labeled rocker or engraved plate wanted?
- Should the 11 PM automation also turn the fan off?

## TPAP note

Removing the HS200 (done 2026-12-04) dropped one of the devices that needs
the TPAP patch (the patched TP-Link integration in
`/config/custom_components/tplink`). Kitchen
Ceiling, Front Lights and the Server Rack and Candle Lamp plugs still need
it, so the patch stays until an official python-kasa release supports TPAP,
and it still has to be removed or rebuilt before Home Assistant upgrades.
The patio bulbs use KLAP, which the released TP-Link integration already
supports.
