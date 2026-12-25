# learn-options-flow

A free options tutor that runs inside your own AI agent. Learn how options work, then practice on real market data in the same chat.

```bash
npx skills add tradernetwork/learn-options-flow
```

Then tell your agent: **teach me options**.

It works with agents that support skills, such as Claude Code, Codex and Cursor. In Claude Code you can also type `/learn-options-flow`. The command needs [Node](https://nodejs.org).

**No terminal?** Paste this into an AI app that can open web links:

```text
Read https://www.tradermatrix.pro/skills/learn-options-flow/SKILL.md and be my options tutor. Start at step 1.
```

A chat app cannot save a progress file, so the tutor ends each lesson with one line to copy. Paste it into your next chat to carry on.

If your app cannot open links, take the same lessons [on the web](https://www.tradermatrix.pro/learn/beginner?utm_source=skill&utm_medium=tutor&utm_campaign=learn-options-flow&utm_content=readme-web), with drawings and practice charts.

## Why not just ask your AI?

It can already tell you what a call option is. It will not run a course for you.

| Just asking | With this tutor |
|---|---|
| A long answer to one question | One short lesson, with a question after each idea |
| Forgets you next week | Keeps your place and what you got wrong |
| No answer key to check it against | Written lessons, each with a quick check and an answer key |
| No market data | Can read real market data with you |

## Practice on real data

| | What your tutor can use | What it needs |
|---|---|---|
| No account | Market breadth and the earnings calendar | One command, no key |
| Free account | The first three trades on the unusual options flow list | A free TraderMatrix account |

For the no-account tools in Claude Code:

```bash
claude mcp add --transport http tradermatrix-free https://api.tradermatrix.pro/api/mcp/free
```

For other apps, and for real flow with a free account, use the [setup steps](https://www.tradermatrix.pro/mcp?utm_source=skill&utm_medium=tutor&utm_campaign=learn-options-flow&utm_content=readme-connect). Then say **let's read some real flow**. Your tutor shows you a real trade, keeps back whether it was tagged bullish or bearish, and asks what you make of it.

The course works without any of this.

## Things to say

| Say | What happens |
|---|---|
| teach me options | Starts at the right lesson for you |
| next lesson | Picks up where you stopped |
| teach me spreads | Goes straight to that topic |
| let's read some real flow | Practice on real trades, once your agent is connected |
| quiz me on options | Five questions, starting with what you got wrong |

Start your agent in the same folder each time, so it finds your progress file.

## What you learn

| Part | Lessons |
|---|---|
| Options basics | Calls and puts · strike, expiration and premium · in, at and out of the money · what moves the price · buying and selling · how much can be lost |
| Flow and levels | What options flow is and how to read it, including bought or sold · price levels |
| One level deeper | The Greeks · right about the stock, still lost · expiration and assignment · reading an option chain · picking a strike and a date · covered calls and cash-secured puts · spreads · options around earnings |

Already know the basics? Say so. It starts you further in. If you already read flow, you can go straight to real trades.

## How it works

- The skill is one file, [`SKILL.md`](skills/learn-options-flow/SKILL.md). Read it before you install it.
- It fetches each lesson from [TraderMatrix](https://www.tradermatrix.pro/learn/beginner). The lessons are free and need no account. We count lesson downloads, with no name or ID attached.
- It keeps your progress in `OPTIONS-FLOW-LEARNING.md` in your current folder. It tells you first, and you can say no. That is the only file it writes.
- Some lessons end with one link to a live page, so you can see the real thing.
- Lesson fixes reach you without an update. To get a newer version of the tutor itself, run `npx skills update learn-options-flow`.

You can also install it from our site: `npx skills add tradermatrix.pro`.

## More free tools

Try [the unusual flow page](https://www.tradermatrix.pro/unusual-activity?utm_source=skill&utm_medium=tutor&utm_campaign=learn-options-flow&utm_content=readme-flow), [the profit calculator](https://www.tradermatrix.pro/calculator?utm_source=skill&utm_medium=tutor&utm_campaign=learn-options-flow&utm_content=readme-calculator) and [every free tool](https://www.tradermatrix.pro/free?utm_source=skill&utm_medium=tutor&utm_campaign=learn-options-flow&utm_content=readme-free).

## Found a mistake?

[Open an issue](https://github.com/tradernetwork/learn-options-flow/issues) with the lesson name and what is wrong. `SKILL.md` is built from the TraderMatrix site, so we make the fix there and copy it here.

## Not financial advice

This is education. It does not tell you what to buy or sell. Options can lose all the money you put in, and some positions can lose more.

## License

The skill file is [MIT](LICENSE). The lessons it fetches belong to TraderMatrix.
