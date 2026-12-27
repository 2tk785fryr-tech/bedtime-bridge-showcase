<p align="center">
  <img src="images/icon.png" width="128" alt="Bedtime Bridge app icon">
</p>

<h1 align="center">Bedtime Bridge</h1>

<p align="center"><b>Up on time, every time.</b></p>

<p align="center"><b>Fits your routine, not the other way round.</b></p>

<p align="center">
For regular schedules, shifts and everything in between. Bedtime Bridge reads your work schedule
from your calendar, or from your week or rotation if you don't keep one, and sets your wake-up
alarms every night, then makes sure you actually get up.
</p>

<p align="center">
  <a href="https://2tk785fryr-tech.github.io/bedtime-bridge-showcase/survey.html">Ask to join the beta</a> ·
  <a href="https://github.com/2tk785fryr-tech/bedtime-bridge-shortcuts">Shortcuts</a> ·
  <a href="https://github.com/2tk785fryr-tech/bedtime-bridge-homeassistant">Home Assistant</a>
</p>

<p align="center"><img src="images/hero.png" alt="Tonight, an alarm ringing, and the snooze countdown on the Lock Screen"></p>

---

## Who it's for

- **Regular schedules:** a 9-to-5 most days, and it handles the exceptions for you: an early
  appointment, a flight, a day off or a vacation, so you never set or cancel an alarm by hand.
- **Shift workers** whose start time changes from day to day: days, swings, nights, rotations.
- **Heavy sleepers** who've slept through an alarm, or turned it off and fallen back asleep.

You shouldn't have to remember to set an alarm, work out what time it needs to be, or hope you
heard it.

Everyone's routine is different. Bedtime Bridge is built to fit yours: your schedule, kept in the
app or in your calendar, how long you need to get ready, the way you get to work, how many alarms
you want, and when you go to bed. Set the parts that matter to you, and leave the rest. The
tutorial starts with where your schedule is and sets the app up to match.

---

## The three parts that matter

### 1. Your shifts

Tell the app when you work, whichever way suits you. No work calendar needed:

- **My week:** the same days and hours each week.
- **A rotation:** pick a ready-made shift pattern or build your own. Change crews from a date,
  give a shift a flex time, and share your rotation with a coworker by link or QR code.
- **Your calendar:** put your shifts in Apple Calendar the way you already do. Not there yet? Pick
  your days or your rotation and the app adds the shifts for the months ahead.
- **An import:** your work's schedule from a file or a calendar link, kept in the app.
- **Move to the app:** already in your calendar? Bring your work schedule, appointments, duty, or
  vacations and days off into the app, one part at a time, and move back any time. Nothing is deleted
  from your calendar.

Kept in the app and want it on your calendar too? **Keep a copy in Calendar** puts your workdays,
and the appointments, duty and vacations you've moved, into a calendar. Move or delete a shift there and
the app follows, with **Put it back** if you change your mind.

Bedtime Bridge knows each shift type ("Days", "Swings", "Nights") and gives each its own wake-up:

- **A fixed time** (always up at 4:30 for Days),
- **a set time before the shift**, or
- **worked back from the drive:** your get-ready time plus the drive, so you leave on time.

Appointments, flights, remote days, vacations and holidays are handled too, each the way you'd
expect: a flight wakes you for the airport (and the right terminal), a remote day skips the drive,
a vacation day lets you sleep. Type an appointment's place by name and pick it from the
suggestions, and set how early you want to be there for just that one.

<img src="images/schedule.png" width="300" alt="My schedule with a Days and Swings rotation">

### 2. Your home

Pick how the app works with your house:

| | |
|---|---|
| **Home Assistant** | The full setup. Home Assistant sets the alarms at bedtime, runs your wake-up and bedtime routines, and steps in with lights and speakers if you're still in bed when you should be up. The backstops work with My week and rotations, appointments get them too, and you set their times in the app. |
| **Apple Home** | Your Home scenes run from the alarm buttons, and a snooze can fade the lights up. Backstops are written as Home automations on your home hub. Add, reset or delete each default scene from the app. |
| **None** | Just the phone. Everything about alarms still works. |

<img src="images/home-system.png" width="300" alt="Settings → Home system">

### 3. How your alarms get set

Set it up once and forget it:

- **A Focus filter (recommended):** when Sleep Focus turns on at bedtime, the app plans tomorrow
  and sets your alarms. Nothing to remember, and it works even if you swiped the app away.
- **A shortcut:** at a time you choose, and it can dim the lights or play music at the same
  time. Or have the automation run the app's own Set Tomorrow's Alarms action, with nothing to
  download.
- **Yourself, from the app:** one tap.

Whichever you choose, the next 2 mornings are always set ahead as a safety net.

<img src="images/how-alarms-set.png" width="300" alt="The How your alarms get set choice">

---

## Your week, your way

- **Coming up is your week.** Tap a day to change just that day: a day off, different hours,
  working from home, or a duty day. Tap an appointment kept in the app to change it.
- **+ Vacation, + Different hours and + Work trip** sit at the top, for a quick change.
- **The next seven days on Tonight, and a month on Coming up.** A red outline means an early wake-up,
  a blue dot a flight or a wake-up event. Edit days changes several at once.
- **This Week and Tomorrow widgets:** see your week on the Home Screen, and tap a day to switch it.
- **Skip until…** takes the alarms off for a few days, and you can undo it any time before then.
- **An evening check:** if you turned off tomorrow's alarm and it's a workday, a notification at 8 PM reminds you.
- **Tomorrow is covered** (off until you turn it on): each evening Tonight says tomorrow is covered,
  or what's missing. **Run when I get home** checks the plan as you arrive.

<img src="images/week.png" width="300" alt="Tonight with your next seven days"> <img src="images/coming-up.png" width="300" alt="Coming up as a month">

---

## Getting you up

- **One alarm is enough for most people.** Stopping an alarm takes a slide, so it's hard to turn
  off by accident, and backstops follow if you're not up. Heavy sleeper, or you tend to turn an
  alarm off and fall back asleep? Add a second or third alarm in Settings.
- **Real alarms.** They ring through Silent mode and Focus, on the Lock Screen and the Dynamic
  Island.
- **Snooze with a countdown** you can see on the Lock Screen.
- **Follow-up rings.** If an alarm goes unanswered, it rings again.
- **Stop means stop, on purpose.** A slide to stop one alarm, a hold to end them all, so a
  half-asleep tap doesn't end your morning. You choose how long the hold is.
- **Change alarms:** one screen for sleeping longer or a changed start. Tap why, then a time
  bubble; the new time and backstops stay at the bottom with the slider. No alarms is red and
  takes a hold; anything that could let you sleep through asks for Face ID.
- **"Am I up?"** With a bed sensor, the app knows if you stopped the alarm but stayed in bed, and
  keeps the later alarms.
- **Backstops** (Home Assistant or Apple Home): if you're still in bed as your deadline nears,
  the house gets louder, step by step: a lamp, then speakers and every light. For work shifts and
  appointments, even one with no drive. Turn them on or off and set every time in Settings →
  Backstops; with Home Assistant, the times are saved there too, so both always match.

<img src="images/alarm-ringing.png" width="300" alt="An alarm ringing on the Lock Screen"> <img src="images/lock-screen-countdown.png" width="300" alt="The snooze countdown on the Lock Screen">

---

## Your evening

- **Wind-down:** a reminder before bed, worked back from your wake-up and your sleep goal, so
  you get the sleep you meant to.
- **Go-to-bed reminders** that get firmer if you're still up.
- **Tomorrow's plan in the evening:** when you're up, when to leave, and why.
- **Home overview** (Home Assistant or Apple Home): one picture of your house and bedroom, with the
  alarm system, doors, garage, lights, fan, curtains and bed. Unlocking or disarming asks for Face
  ID, and the garage can only be closed.

<img src="images/tonight.png" width="300" alt="Tonight with tomorrow's plan">

## Your morning

- **Leave-by reminders** from live traffic (Apple Maps, Google or TomTom), checked again in the
  morning.
- **Bad-weather extra time:** bad weather from wake-up to arrival moves your alarms earlier, with time to clear snow off the car or drive slower on wet or icy roads. You set how much.
- **Where the drive starts:** from home, or from where you're staying when away. Your morning
  shows it, with Change.
- **Get ready, then leave:** the Lock Screen countdown can show when to get ready first, then when to
  leave.
- **Good Morning** turns off Sleep Focus and starts your morning routine.
- **Sleeping-in mornings:** on a day with nothing on, no alarm, and an easy way to say you're up.

<img src="images/morning.png" width="300" alt="Your morning with the leave-by time">

## Your routine

Settings → Your routine holds the things that make your mornings yours, each one optional:

- **Your way to work, in legs:** drive, train, walk or bike, each with its own extra minutes, and
  another way for one morning (or Just drive).
- **Stops:** a quick one on the way (coffee), a place before work (the gym, daycare), or a workout
  at home. On chosen days, or added or skipped for one morning. A stop that moves your alarm moves
  go to bed the night before too.
- **Get ready and sleep goal for each kind of morning:** work, appointments and days off.
- **A sound for each kind of alarm**, so you know what the morning is.
- **Up by on days off:** one gentle alarm to keep your body clock steady.
- **Never before and Never after:** a guard for when a calendar event has the wrong time.

<img src="images/routine.png" width="300" alt="Settings → Your routine">

---

## And more

- **Naps** with one alarm by default. Pick the event you need to be up for, and the nap ends in time.
- **Temporary alarms** for a one-off early start, without touching your plan.
- **Military duty days** on a rotation, with muster times, kept in the app or in a calendar. Duty
  moved, swapped, or going underway? Fix it in a few taps, with Undo.
- **Widgets, Live Activities, Control Center controls and Siri.**
- **Trips:** times show in the time zone where they happen, your work week stays on home time, the
  morning weather follows you, and a flight shows once. Time off with flights counts as away by
  itself, and a trip can have several places to stay.
- **Weekly summary** of the week ahead.
- **History:** what happened each day: bed time, hours slept, alarms and snoozes.
- **Briefings:** a short spoken morning and bedtime rundown.
- **Settings grouped by what they're for:** waking up, your schedule, getting to work, going to
  bed and your smart home. New setups start grouped; **Show all options** brings back the full list.
- **Your clock, your icon:** 12- or 24-hour, and a choice of app icons.

<img src="images/widgets.png" width="300" alt="Widgets on the Home Screen">

---

## Set up in minutes

A short setup walks you through your work schedule, your home and how your alarms get set, and
the app asks for a permission only when a feature needs it. **See how it works** (a short
walkthrough of a night and a morning) and a **Quick tour** of the main screens are in Settings.

<img src="images/tutorial.png" width="300" alt="The first How to use page">

---

## Works with

- **[Bedtime Bridge shortcuts](https://github.com/2tk785fryr-tech/bedtime-bridge-shortcuts):**
  ready-made shortcuts for bedtime, good morning, naps, wind-down and more.
- **[Bedtime Bridge for Home Assistant](https://github.com/2tk785fryr-tech/bedtime-bridge-homeassistant):**
  the integration and blueprints for the full house setup.

---

<p align="center"><b>Up on time, every time.</b></p>
