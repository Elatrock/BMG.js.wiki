# BMG.js
This tool was created to solve one of **[BMG's](https://github.com/bloodwiing/BrawlMapGen)** most limiting aspects: being server-side friendly. Unlike its C# counterpart, `BMG.js` can be used as a web service and accept requests out of the box.

## Table of Contents
- How it works
- Options
- Preset

### How it works
Much like [the original program](https://github.com/bloodwiing/BrawlMapGen), `BMG.js` uses vector graphics to draw high-quality images from an array of strings. It uses the blazing-fast NodeJS [sharp](https://github.com/lovell/sharp) module to composite the image together.

`BMG.js` first reads a preset file in `json` format, preloads everything defined in it, and then waits for requests. It accepts a JavaScript `object` with a specific format (more info in Options), and returns a `Buffer` object.

### Options
This `object` format is the one that will be passed with each request. It allows the user to override specific information defined in the preset on a per-request basis for easy customization. Every time a user sends it, BMG will return a `Buffer`.

Read more here:

### Preset
Preset files allow you to highly customize the behavior of BMG, such as adding new `Tiles`, `Environments` and `Gamemodes`. Set your own rules to change BMG's behavior.

Read more here: