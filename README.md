# @balmli/homey-moment

[Moment.js](https://momentjs.com/) 2.31.0 packaged for Homey apps, with its TypeScript declarations. The minified build is vendored in `lib/`, so the package has no runtime dependencies.

For time zone support, use [@balmli/homey-moment-timezone](https://github.com/balmli/node-homey-moment-timezone), which builds on this package.

## Install

The package is published on the public npm registry, so no token is needed:

```bash
npm install @balmli/homey-moment
```

```js
const moment = require('@balmli/homey-moment');
```

Requires Node.js 24 or later.

## Updating Moment.js

Copy `min/moment.min.js` and `ts3.1-typings/moment.d.ts` from the `moment` npm package into `lib/`, then run `npm test`.

## Publishing

Publishing a GitHub release runs the `Publish to npm` workflow, which publishes to npmjs.org with npm trusted publishing. Bump `version` in `package.json` first.

## License

ISC. Moment.js is MIT licensed, see [LICENSE-moment](LICENSE-moment).
