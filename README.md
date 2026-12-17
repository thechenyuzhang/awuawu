# Awuawu · Can you describe a bigger jump without saying “higher”?

[Watch the recorded demo](https://www.youtube.com/watch?v=P8WPoWpo8R4) · [Read the game loop](src/index.js)

I wanted a learner to see what a line of natural language could change in a program. When the runner hits a cactus, the game pauses. The learner has to suggest a better jump in a complete sentence without using *high* or *higher*. On the next run, the trajectory gives the learner something concrete to explain.

## Two ways to clear the same cactus

| Challenge | Example reasoning | What the code does |
|---|---|---|
| Describe a change to the jump | “Push off the ground with more force.” | If the model reply contains `good job`, the game sets `TREX_JUMP_SPEED` to 20 and restarts. |
| Keep the effort fixed and change gravity | “Decrease the pull of gravity.” | The second level looks for `decrease` and sets `GRAVITY` to -30. |

These are illustrative answers. In [`update`](src/index.js#L645-L661), launch speed sets the initial velocity. Gravity changes that velocity on every frame. The second challenge asks the player to explain a different cause for a similar effect.

The word checks also expose a teaching problem. “Do **not** decrease gravity” contains the accepted substring. I would ask the learner to predict the next trajectory before replaying it and compare that prediction with the result. Passing a level alone tells us little about understanding.

<details>
<summary>Game controls and local setup</summary>

The historical setup uses Node 18. [Webpack](webpack.config.js) builds into `docs/`.

```sh
npm ci && npm start
```

Press Space to start or jump. Follow `createControlPanel`, `handleInput` and `update` in [the entry point](src/index.js). The demo records an earlier build. Live model feedback requires a protected service, with credentials kept out of the client. No learner outcomes were measured.

</details>

[Original demo notes (archive)](https://github.com/thechenyuzhang/awuawu/blob/296b99fe73e5fe02770723d1e2722140572053d3/README.md)

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)
