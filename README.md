# Crowd Lab

**What should you submit to a guess-the-crowd puzzle when half the room just asked an AI?**

Crowd Lab simulates crowds made of two kinds of player: humans who think a few steps ahead, and players who paste the puzzle into an AI assistant and submit its answer. It then tells you which answer actually wins against that crowd, and which answer still holds up if your guess about the crowd is wrong.

Paste any puzzle in plain English. Claude reads the rules, writes a scoring function, tests it, and estimates what AI-assisted entrants will submit. The simulator does the rest.

**Demo video (50 s):** [docs/crowd-lab-demo.mp4](docs/crowd-lab-demo.mp4)

![Crowd Lab](docs/crowd-lab-hero.png)

## The finding that started it

I play daily game-theory puzzle contests. Recently the textbook answers stopped winning, because a big share of entrants now ask a chatbot and submit whatever it says. Classic models of human reasoning (level-k, cognitive hierarchy) say nothing about that part of the crowd, so I built a tool that does.

In "guess 2/3 of the average", the best answer depends heavily on how many players use AI:

| No AI-assisted players | Everyone uses AI |
|---|---|
| ![0% AI](docs/ai-0.png) | ![100% AI](docs/ai-100.png) |
| Best guess **20** | Best guess **12** |

## How it works

1. **Claude models the puzzle.** Claude turns the plain-English rules into a game: the answer space, the player count, and a scoring function. The app tests that function on random crowds before trusting it. If the function fails, Claude gets the error back and one chance to fix it.
2. **Humans think in steps.** In the cognitive-hierarchy model (Camerer, Ho & Chong, 2004), reasoning depth is Poisson-distributed with mean τ. Naive players go with their gut. Each deeper level responds to the levels below it, and nobody responds perfectly: choices follow a logit (quantal) response with precision λ.
3. **AI-assisted players** submit from a distribution of likely assistant answers. That distribution is a stated assumption, and you can edit it.
4. **Monte Carlo with common random numbers.** Every candidate answer is scored against the same sampled rivals, so the comparison between answers is fair. Results come with standard errors.
5. **Stress test.** The app re-solves the game across 36 crowds (AI share × thinking depth) and reports the **min-max-regret** pick: the answer whose worst-case shortfall is smallest.

![Stress test](docs/stress-test.png)

It also has a dark mode:

![Dark mode](docs/crowd-lab-dark.png)

## Built with Claude

I designed and built Crowd Lab with Claude. Inside the app, Claude turns plain-English rules into a validated game model. The simulation runs in a Web Worker, so the page stays responsive.

## Source code

The source code is kept private for now. I'm happy to share access with reviewers on request.

— Shivansh Agarwal, IIT Delhi (Mathematics & Computing)
