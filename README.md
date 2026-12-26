# LaseSentry

[Download 1.2.0](https://github.com/Tokinnsss/LaseSentry/releases/tag/v1.2.0) · [Issues](https://github.com/Tokinnsss/LaseSentry/issues)

Something is watching you. Once in an hour or two a tall clawed monster with a clock instead of a face appears in the distance, stares at the player and falls apart when approached.

## Features

- Rare appearances. Every player has their own timer, 60 to 120 minutes of play time by default. It is saved between sessions and restarts.
- Smart placement. The sentry stands about 50 blocks away on solid ground, only where the player can really see it, and first looks for a spot just outside the screen.
- It watches. The head follows the player, the body turns with a jerk once a second, like a clock hand.
- It never lets you close. When anyone comes within 20 blocks, it scatters into black particles. If nobody comes, it disappears after 5 minutes.
- Harmless. It deals no damage and cannot be hit. Pure atmosphere.
- Custom model. A 3.5 block tall animated monster with a clock that glows in the dark.
- Considerate. It does not come to players who are in creative or spectator mode, gliding, riding or in a boat.
- Preview mode. Admins can place a sentry and watch it stand, walk or run.

## Commands

- `/sentry watch [player]` — call the sentry now
- `/sentry spawn` — place a preview sentry where you stand
- `/sentry stand` — the preview sentry stands
- `/sentry walk` — it sneaks around a square
- `/sentry run` — it runs around the same square
- `/sentry remove` — remove the preview sentry
Permissions: lasesentry.admin (operators). The command also works as /chasovoy.

## Resource pack

- LaseSentry-pack.zip is required and must be the same version as the jar. Add its assets folder to your server resource pack (with ChronoBorder: plugins/ChronoBorder/pack-overrides/), or upload the zip and put a direct link to it in resource-pack in server.properties.

## Notes

- Bedrock cannot show the model, so Bedrock players see a motionless enderman in the same place. This can be turned off with bedrock-enderman.
- Restart the server after editing config.yml.

## Requirements

- Paper or Purpur 26.3, tested on Purpur 26.3
- Java 25+

## Downloads

This repository contains documentation and release files. Download the following assets from the release page.

- `LaseSentry-1.2.0.jar`
- `LaseSentry-pack.zip`

## Gallery

![LaseSentry 1](gallery/1.jpg)

![LaseSentry 2](gallery/2.jpg)

![LaseSentry 3](gallery/3.jpg)

## License

All Rights Reserved.
