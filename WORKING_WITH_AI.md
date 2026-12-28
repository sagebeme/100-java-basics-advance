# Working With AI in This Course

AI tools can write many of the exercises here for you. That gets the exercise done, and you learn very little. This page is about using them so that you still learn Java: try first, use AI as a tutor, and later check its work like a careful colleague would.

You don't need any AI tool to finish this course, and you never need to pay for one.

## Try by yourself first

Anthropic, a company that sells AI tools, ran [an experiment with 52 mostly junior developers](https://www.anthropic.com/research/AI-assistance-coding-skills) who had to learn a Python library they'd never used. One group could ask an AI for help, the other couldn't. In a quiz right afterwards, the AI group averaged 50% and the group who coded by hand averaged 67%. The biggest gap was on finding bugs. The AI group finished about two minutes sooner, too small a difference to rule out luck.

How people used the AI mattered. Those who let it write or fix everything averaged under 40%. Those who asked it to explain things, or asked about ideas and wrote the code themselves, averaged 65% or more.

Don't read too much into one study. It was small, it covered one library, the quiz came minutes after the task, and the groups by "how they used it" had only 2 to 7 people each, so it can't prove that asking for explanations *causes* better scores. But it fits what Day 13 teaches: you get good at finding bugs by finding bugs.

So, for every exercise:

1. Read the day's README and write your own attempt, even a broken one.
2. Run the tests and read the error yourself.
3. Look at the day's **🆘 Stuck?** or **📌 Notes & reference** section.
4. Still stuck after about 20 minutes? Now ask an AI, with one of the questions below.

## Questions that teach you, and questions that don't

Always show your own code and the exact error. Then ask for one of these:

| You want | Ask something like |
|---|---|
| To understand an error | "Explain this stack trace line by line. Don't fix it: `Index 3 out of bounds for length 3 at Weighbridge.totalNet(Weighbridge.java:14)`" (Day 13) |
| A nudge | "My `countRed` returns 2 but the test expects 3. Give me one hint, not the answer." |
| An idea explained | "Why does `name == "Othaya"` give false when both say Othaya? Show me with a different example from mine." |
| A review | "My tests pass. What did I miss? List the problems, and let me fix them." |
| To check yourself | "Quiz me on `Map` and `Set` from Day 9. One question at a time, and wait for my answer." |

These get the work done and cheat you of the learning:

- "Do Day 8 exercise 1 for me."
- "Fix this," with the code pasted in and nothing else.
- "Make the tests pass." An AI can do that by changing the test.
- Asking again and again until it works, without knowing why it works now.

If you do end up with an answer you didn't write, close it, wait a little, and write it again from memory.

## Tools

Checked on 29 December 2026. Plans change often, so follow the link before you decide.

| Tool | What it is | Free or paid |
|---|---|---|
| A chat app: [ChatGPT](https://chatgpt.com/pricing/), [Claude](https://claude.com/pricing), [Gemini](https://gemini.google/subscriptions/) | A web page or phone app you type questions into. It sees only what you paste. **Enough for everything in this course.** | Each has a free version with limits |
| [GitHub Copilot](https://docs.github.com/en/copilot/get-started/plans) | Suggests code and answers questions inside your editor | A limited free version, a free plan for verified students, and paid plans |
| [OpenCode](https://opencode.ai/docs/) | An open source assistant that can read and change the files in your project | The tool is free. You connect it to a model you choose, and many models cost money. Its docs also list [some free ones](https://opencode.ai/docs/zen/) and [running one on your own computer](https://opencode.ai/docs/providers/) |
| [Codex](https://developers.openai.com/codex/pricing) | OpenAI's assistant that can read and change the files in your project | Included with free ChatGPT, with limits. OpenAI's pages disagree on whether that covers the terminal version (the CLI): the [help page](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) says Codex is in every plan, while the pricing page lists only the desktop app under Free |
| [Claude Code](https://code.claude.com/docs/en/setup) | Anthropic's assistant that can read and change the files in your project | Paid: it needs a paid Claude plan or a Console account (pay for what you use). The free Claude plan doesn't include it |

Two of them have a setting made for learners:

- **ChatGPT's [study mode](https://help.openai.com/en/articles/11780217-using-study-mode-in-chatgpt)** asks you questions and explains step by step, instead of only giving the answer. It's available on the free plan.
- **Claude Code's [Learning style](https://code.claude.com/docs/en/output-styles)** leaves small pieces of the code for you, marked `TODO(human)`, and waits while you write them. Turn it on with `/output-style Learning`. It still writes the rest itself, so save it for your own projects, not the exercises.

In the first 30 days, turn off suggestions that finish your code as you type. They answer before you've had time to think.

### This repo has rules for AI tools

[AGENTS.md](AGENTS.md) asks AI tools to act as a tutor here: hints first, no copying from `_end/` or `solution/`, no changing tests. Codex, Copilot and OpenCode say they read a file with that name, and Claude Code reads it through `CLAUDE.md`. We haven't tested how well each one follows it.

It's a request, not a lock. A tool can ignore it or forget it, and you can always talk it out of the rules. You're the one who decides to learn.

A chat app can't see that file, so start with this:

```text
I'm a beginner learning Java. Be my tutor. Give me one small hint at a time and
wait for me to try. Don't write the answer unless I've tried and I ask for it.
Don't change the tests. Here is the task, my code and the error:
```

## Never paste these

Treat a chat box like a letter to a company you don't know. Before you paste, look for:

- passwords, API keys and tokens (yours or anyone's)
- `.env` and `config.local.properties` files, or a screenshot with one open (Day 35)
- other people's data: real names with phone numbers, M-Pesa messages, a customer list, your employer's code

Swap in made-up values first: `0700000000`, `test@example.com`, `YOUR_KEY_HERE`. If a real key does get out, cancel it and make a new one. Deleting the chat isn't enough.

An assistant that reads your project can open those files itself, so keep real secrets out of the folder while you use one.

## Check AI work before you keep it

AI code can look right and still be wrong. From the middle of the course on, when you do let it write something:

1. **Keep the change small.** Ask for one method, not a whole project. Commit your own work first, so `git diff` shows exactly what the AI changed.
2. **Read every line.** If you can't explain a line out loud, ask what it does. If you still can't explain it, don't keep it.
3. **Look for made-up things.** AI tools sometimes invent a method or a library that doesn't exist. `javac` catches a made-up method. For a library, find its real page and check the name letter by letter before you add it to a `pom.xml`. Look up methods in the [Java docs](https://docs.oracle.com/en/java/javase/21/docs/api/).
4. **Run all the tests**, and check that `git diff` shows no change to a test file you didn't ask for.
5. **Don't trust its tests just because they're green.** Day 79 has [an exercise](day79/README.md#-are-the-ais-tests-any-good) on finding out whether they check anything.

The rest is the same for your code and the AI's: [How We Write Code in This Course](CODING_RULES.md).

## Sources

All opened on 29 December 2026: the study and the tool pages linked above, and the pages on instruction files for [Claude Code](https://code.claude.com/docs/en/memory), [Codex](https://developers.openai.com/codex/guides/agents-md), [Copilot](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions) and [OpenCode](https://opencode.ai/docs/rules/).
