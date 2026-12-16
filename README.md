# Awuawu • Teaching through a running game

A 3D runner turns an instruction-writing exercise into a visible game challenge. The first prompt asks a learner to describe a larger jump without using “high” or “higher”.

## How it works

Watch the [original demo](https://www.youtube.com/watch?v=P8WPoWpo8R4), then read [the entry point](src/index.js). Follow `createControlPanel`, `handleInput` and `update` to see how text input and movement share the scene.

[Webpack](webpack.config.js) builds `src/index.js` into `docs/`. For a local code walkthrough, use the original Node 18 toolchain. Keep API keys out of client bundles. The historical feedback path needs a protected service for live use.

## Local setup

```sh
npm ci && npm start
```

## What you can inspect

The runner and its prompt rules are present in the source. The recording documents an earlier build. No model feedback or learner evaluation was run.

Local verification covered syntax in 3 JavaScript or TypeScript files. The command above is a setup path. A complete application build remains unverified.

[Original demo notes at the original revision](https://github.com/thechenyuzhang/awuawu/blob/296b99fe73e5fe02770723d1e2722140572053d3/README.md)
