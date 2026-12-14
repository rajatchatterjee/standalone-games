# Standalone Games

Single-file HTML games that run in any browser.

- **Tidy Corners** (`tidy-corners.html`): a drag-and-drop room tidying game with thirty-six levels, starring Kachori, a fluffy white cat. The room picker has four sections, one shown at a time: Christmas (her Christmas Tree and Christmas Eve), Kachori's Paradise (her Snack Corner and Bow Bedroom), Classic Rooms (Desk Corners, Cozy Nooks, Colour Pop) and Diwali (her Doorstep and Diwali Night).

Play online: https://rajatchatterjee.github.io/standalone-games/tidy-corners.html

## Install as an app

Open the link on a phone or tablet and add it to the home screen (Safari: Share, then Add to Home Screen; Chrome: the Install button in the game or the ⋮ menu). It opens full screen with Kachori's icon and works offline.

## Seasonal switches (Christmas and Diwali)

At the top of the script in `tidy-corners.html`:

```js
const DIWALI={look:false,levels:true};
const XMAS={look:true,levels:true};
```

- `XMAS.look`: snowy red-and-green colours, pine garlands, snowfall on finishing a room, Kachori's Santa hat and holly collar
- `XMAS.levels`: the two Christmas rooms (8 levels) with tappable sleigh bells and a snow globe
- `DIWALI.look`: festive colours, marigold garlands, fireworks on finishing a room, Kachori's marigold collar
- `DIWALI.levels`: the two Diwali rooms (8 levels) with tappable firecrackers

Turn on only one season's `look` at a time; the season that is switched on gets the first tab. Set a season's `levels` to `false` to hide its rooms. Commit `4e53954` is the last version without any Diwali code.
