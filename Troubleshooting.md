### Troubleshooting

1. Make sure your `settings.json` is formatted correctly, here is an example of what the full contents of a file should look like:
```json
{
  "UPDATE_ENDPOINT": "https://updates.goosemod.com/smartcord",
  "NEW_UPDATE_ENDPOINT": "https://updates.goosemod.com/smartcord/",
  "BACKGROUND_COLOR": "#202225",
  "IS_MAXIMIZED": false,
  "IS_MINIMIZED": false,
  "WINDOW_BOUNDS": {
    "x": 2,
    "y": 22,
    "width": 1596,
    "height": 876
  }
}
```
2. Make sure your update endpoints are correct, common mistakes:
 - `UPDATE_ENDPOINT` should **not** end with a `/`
 - `NEW_UPDATE_ENDPOINT` **should** end with a `/`
