# Awuawu · Can you describe a bigger jump without saying “higher”?

[Watch the recorded demo](https://www.youtube.com/watch?v=P8WPoWpo8R4)

When a runner hits a cactus, “jump higher” is the obvious instruction. This language-learning prototype removes that shortcut. The learner must express a change in movement while avoiding “high” and “higher.” The running game gives the instruction a visible purpose.

## Three ways to describe the same obstacle

| Fictional instruction | What the challenge tests |
|---|---|
| “Jump higher.” | The intention is clear, but the wording breaks the rule. |
| “Clear the top of the cactus with room to spare.” | Can the learner express the desired change indirectly? |
| “Jump whenever a cactus appears.” | This changes timing or automation, a different request from jump size. |

These examples describe intended distinctions in the prompt. They are not model responses.

## From text to movement

The [game entry point](src/index.js) contains the control panel, text handler and update loop. Trace `createControlPanel`, `handleInput` and `update`. The source also separates an automatic-jump flag from a jump-speed setting. A useful interface should make it clear which setting a sentence changed.

[Webpack](webpack.config.js) builds the scene into `docs/`. The historical toolchain uses Node 18. Inspect the frontend integration before attempting live feedback. Model credentials belong in a protected service.

## Run locally

```sh
npm ci && npm start
```

## Prototype scope

The runner and its prompt rules are present in the source. The recording documents an earlier build. No model feedback or learner evaluation was run.

For a learning study, ask players to describe a different movement after the first challenge. Count whether they can apply the idea to a new obstacle without repeating the suggested words.

[Original demo notes (archive)](https://github.com/thechenyuzhang/awuawu/blob/296b99fe73e5fe02770723d1e2722140572053d3/README.md)

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)
