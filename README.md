# learn-options-flow

A free options tutor that runs inside your own AI agent. It teaches one short lesson at a time, asks you questions, quizzes you, and remembers where you stopped.

```bash
npx skills add tradernetwork/learn-options-flow
```

Then tell your agent: **teach me options**.

It works with agents that support skills, such as Claude Code, Codex and Cursor. In Claude Code you can also type `/learn-options-flow`.

## What you learn

| Part | Lessons |
|---|---|
| Options basics | Calls and puts · strike, expiration and premium · in, at and out of the money · what moves the price · buying and selling · how much can be lost |
| Flow and levels | What options flow is and how to read it · price levels |
| One level deeper | The Greeks · right about the stock, still lost · expiration and assignment · reading an option chain · picking a strike and a date · covered calls and cash-secured puts · spreads · options around earnings |

Already know the basics? Say so. It starts you further in.

## How it works

- The skill is one file, [`SKILL.md`](skills/learn-options-flow/SKILL.md). Read it before you install it.
- It fetches each lesson from [TraderMatrix](https://www.tradermatrix.pro/learn/beginner). The lessons are free and need no account. We count lesson downloads, with no name or ID attached.
- It keeps your progress in `OPTIONS-FLOW-LEARNING.md` in your current folder. It tells you first, and you can say no. That is the only file it writes.
- A few lessons end with one link to a live page, so you can see the real thing.

You can also install it from our site: `npx skills add tradermatrix.pro`.

## Not financial advice

This is education. It does not tell you what to buy or sell. Options can lose all the money you put in, and some positions can lose more.

## License

The skill file is [MIT](LICENSE). The lessons it fetches belong to TraderMatrix.
