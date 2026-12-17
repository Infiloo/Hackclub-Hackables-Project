# Can an AI agent build my app?

An explorable about AI agents that work with your PC.

You ask an agent to build a small app. It writes code, runs it, and tries again if something breaks. The page lets you play with two sliders: how often one attempt works, and how many attempts the agent gets. Two bars show the chance the app gets finished. One bar is an agent that never sees error messages. The other is an agent that reads them and learns from each failure. You can also press a button and watch the agent try.

## What is inside

- A slider for the chance that one attempt works (10% to 90%).
- A slider for the number of attempts (1 to 10).
- Two bars with the chance the app gets finished, with and without error feedback.
- A short verdict that changes as you drag.
- A "Let the agent try" button that plays a few attempts.
- A short text at the end that explains the math.

The math is simple. Without feedback, the chance to finish in n attempts is `1 - (1 - p)^n`, where `p` is the chance one attempt works. With feedback, every failure raises the next attempt's chance by 15 points, up to 95%.

## How to run it

Open `index.html` in a browser. That's it. No install, no build step, no login.

## Built with

- Plain HTML, CSS and JavaScript in one file.
- No libraries, no frameworks, no images, no external fonts.

## Credits

Built by Infiloo for the Hack Club Explorables Challenge. The starting point was the official [Explorables tutorial](https://explorables.hackclub.com/tutorial). All code is my own.
