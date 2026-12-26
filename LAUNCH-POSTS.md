# Launch posts

Working drafts for sharing this repo. Edit them so they sound like you. Fill in anything in [brackets].

Before you post anywhere:

- Read that site's current rules. Some subreddits ban links to your own work, or want you to ask a moderator first.
- Say that you work on TraderMatrix. Every draft below does.
- Post to one place at a time, on a day when you can answer comments for a few hours.
- Do not ask friends to upvote.

## Hacker News

Hacker News does not allow AI-written text in posts or comments. These are facts to work from, not text to paste. Write the post and every reply yourself.

**Title:** Show HN: An options trading tutor that runs inside your coding agent

**Link:** https://github.com/tradernetwork/learn-options-flow

**Points for your first comment:**

- Who you are, and that you work on TraderMatrix, which sells a paid product.
- Why you built it: [your real reason].
- What it is: one Markdown file. No code runs. The agent fetches 16 short lessons and asks a question after each idea.
- What it writes: one progress file in the current folder. It tells you first, and you can say no.
- What is open and what is not: the skill file is MIT. The lessons are free to read, but they belong to TraderMatrix.
- What you count: lesson downloads, with no name or ID attached.
- What needs an account: the lessons do not. Practice on real options flow needs a free one, and shows three trades.
- What you want to know: [one real question, such as where the tutor lost you].

**Questions to expect:**

| Question | The facts |
|---|---|
| Why not just ask the model? | It knows the material. The skill adds an order, a check after each lesson, and a record of what you got wrong. |
| Is this an ad? | It is free and it links to our site. Some lessons end with one link to a live page. |
| Can the model still get things wrong? | Yes. The lessons have written answer keys, but the model explains them in its own words. |
| Does it give trade ideas? | No. The file tells the agent that real trades are reading practice only. |

## Reddit: r/ClaudeAI

**Title:** I made a free skill that teaches you options trading inside Claude Code, one short lesson at a time

**Body:**

Full disclosure: I work on TraderMatrix, and the lessons come from our site. The skill and all 16 lessons are free, with no account.

Ask Claude about options and you get a good answer to one question. I wanted it to run a course. So this skill makes it teach one idea, ask you a question, wait, and only then move on.

What it does:

- Asks if you have traded options before, then starts you in the right place
- Teaches one short lesson at a time and ends each with a quick check
- Keeps your progress in one file in your folder. It asks about what you got wrong before it goes on
- Can practice on real options flow with you. This part needs a free account and shows three trades

Install:

    npx skills add tradernetwork/learn-options-flow

Then say "teach me options".

It is one Markdown file, so you can read all of it before you install: https://github.com/tradernetwork/learn-options-flow

One thing I learned while testing: when the tutor shows you a real trade, it has to hide several fields, not just the bullish or bearish label. The other fields give the answer away too.

If you try it, tell me where it lost you or taught something badly. That helps more than a star.

## Reddit: r/options

This one has to be useful with no link at all. If the rules do not allow links to your own work, delete the last paragraph and post the rest.

**Title:** "Big put volume" does not mean bearish. Four questions to ask before you copy a flow alert

**Body:**

A flow alert says someone traded 2,900 puts on a stock. It looks bearish. It might be the opposite. Here is what I check first.

**1. Were the puts bought or sold?** Someone who buys puts gains if the stock falls. Someone who sells puts is usually fine if the stock stays flat or goes up. Same contract, same size, opposite view. Most tools guess the side from where the trade filled between the bid and the ask. A fill near the ask suggests a buyer. A fill near the bid suggests a seller. In the middle, nobody outside knows.

**2. Is it new?** Compare the day's volume with open interest. If volume is higher than open interest, at least some of it must be new or traded back and forth during the day. If it is lower, it could all be people closing old positions.

**3. Is it one order or a whole day?** Many lists show the day's total for a contract. A big number can be hundreds of small trades with nothing to do with each other.

**4. What is the other half?** You see one leg. It could be a hedge on shares, or one side of a spread. The tape does not tell you.

After all four, the honest answer is often "I can't tell". That is still useful, because it stops you from copying a trade you don't understand.

What do you check that I left out?

*Disclosure: I work on TraderMatrix. We made a free tutor that teaches this inside Claude Code, Codex or Cursor. The lessons need no account: https://github.com/tradernetwork/learn-options-flow*
