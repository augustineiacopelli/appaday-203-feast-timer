# Feast Timer | AppADay 203

Feast Timer runs several named kitchen timers at once for Thanksgiving dinner. Pick a dish, scale the turkey by weight, or set a serve time and let it work backward to when each dish should start. Timers survive sleep and refresh, alerts repeat until dismissed, and each ends with a thermometer check.

**Live:** https://augustineiacopelli.github.io/appaday-203-feast-timer/
**Portfolio:** https://augustineiacopelli.github.io/appaday/
**Category:** P, Productivity and Life

## How to use

1. Tap **Start kitchen** once so alarms can play sound on iPhone.
2. Tap any dish to open its sheet. The turkey scales by weight (8 to 24 lb, unstuffed at 325&deg;F, high end of the USDA range, 1.5 times longer and labeled "at least" when frozen). The ham scales by weight and cut, with a 140&deg;F or 165&deg;F target depending on whether it was packaged in a USDA inspected plant.
3. Choose **Start now** to run it immediately, or **Add to plan** to schedule it.
4. In **Serve at planner**, set dinner time. The turkey finishes 35 minutes early for a 20 minute rest and 15 minutes of carving, pies finish 2 hours early to cool, and every other dish lands 5 minutes before serving. The planner shows each start time, flags dishes that are already late along with the earliest serve time every dish can meet, and warns when two oven dishes more than 25&deg;F apart overlap. **Queue timers** schedules them all.
5. When a queued dish should go in, a start alert fires. When a timer ends, the screen flashes, a chime repeats every 1.8 seconds, and the phone vibrates until you dismiss it. The card then asks for a thermometer check with **It is ready** or **Needs 10 more minutes**. Marking the turkey ready offers to start its rest.

## Features

Multiple named timers with an animated progress ring, Pause and Resume, Plus 5 min, and Delete. Ten dish presets plus custom timers with eight color and icon pairs, so color never carries meaning alone. Every timer is stored as absolute clock times in localStorage (`appaday.203.state`), so refreshing, sleeping, or backgrounding the page never loses time, and pending alerts come back after a reload. Screen Wake Lock keeps the display on while timers run, with a "Keep this screen open" chip when it is unavailable. Settings cover sound, vibration, three volume steps, a test alert, and clearing all timers through an in app confirm panel.

## Honest limit

A locked phone or a backgrounded Safari tab suspends JavaScript, so an alarm sounds when you return to the app rather than at the exact second. The times stay exact. Keep the screen open and unlocked while cooking.

## Tech

One self contained `index.html` with vanilla HTML, CSS, and JavaScript. The only external resource is the Fraunces Google Font. Web Audio for the chime, the Vibration API, and the Screen Wake Lock API. The falling leaf decoration and the flashing alert are removed under `prefers-reduced-motion`. Pure timing functions (`turkeyMinutes`, `hamMinutes`, `planDinner`, `advance`, `ringOffset`) take `now` as an argument and pass 32 fixture assertions with an injected clock.

Food safety guidance follows USDA recommendations. The thermometer has the final word.

Part of AppADay, one complete web app shipped every day.
