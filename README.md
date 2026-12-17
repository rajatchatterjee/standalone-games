# Standalone Games

Single-file HTML games that run in any browser.

- **Tidy Corners** (`tidy-corners.html`): a drag-and-drop room tidying game with fifty-two levels, starring Kachori, a fluffy white cat. The room picker shows one section at a time: Christmas (her Christmas Tree and Christmas Eve), Kachori's Paradise (her Snack Corner and Bow Bedroom), Classic Rooms (Desk Corners, Cozy Nooks, Colour Pop) Diwali (her Doorstep and Diwali Night), New Year (her Countdown Party and New Year's Day) and Makar Sankranti (her Kite Terrace and Sankranti Kitchen). The season in progress gets its own tab; the rest sit under Festivals.

Play online: https://rajatchatterjee.github.io/standalone-games/tidy-corners.html

- **Horde Gates** (`horde-gates.html`): a zombie squad runner in the style of the mobile game ads. Drag to steer your squad through math gates (+10, ×2, −8, ÷2), shoot barrels for extra soldiers or gun upgrades, survive the zombie waves and take down the boss at the end of each level.

  Play online: https://rajatchatterjee.github.io/standalone-games/horde-gates.html

## Install as an app

Open the link on a phone or tablet and add it to the home screen (Safari: Share, then Add to Home Screen; Chrome: the Install button in the game or the ⋮ menu). It opens full screen with Kachori's icon and works offline.

## Seasons

The game switches its festive look on by date, using the `SEASONS` calendar at the top of
the script: the season in progress gets the first tab and its decorations, and every other
season's rooms stay playable under **Festivals**. Add `?season=diwali` (or any season id, or
`none`) to the URL to preview one.

New seasons are added ahead of time by a scheduled task that follows
[`tools/SEASONS.md`](tools/SEASONS.md).
