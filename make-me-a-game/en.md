---
description: "How I made a game with Opus 5.5 and did not write a line of code: a web version, a port to Defold in 19 days, and a thousand commits of micro-decisions."
date: 2026-12-25
updated: 2026-12-25
lang: en
canonical_url: https://byv.sh/make-me-a-game/
tags: ["Claude Code", "Opus 5.5", "Defold", "game development", "AI agents"]
---

# “Make Me a Game” and a Thousand More Decisions

Originally published at [byv.sh/make-me-a-game](https://byv.sh/make-me-a-game/).

![A character in a red dress on a skyscraper roof in a pixelated city at sunset](cover.png)

> In this article I tell how I made a game with Opus 5.5. First it was a web version for the browser, then I moved it to
> another engine and another language. In all this time I did not write a single line of code.

Video of the game: https://www.youtube.com/watch?v=tGEtUmmyMt0

In September 2026 Opus 5.5 was released, and I decided to raise the bar again and give it even more work. First you
trust the model with one line of code, then with a method, a class, a whole module. Every time you think that this is
the limit, and then you get used to it. For me the next step was the whole project.

When you are a tech person and you have been programming for 20+ years, it is not easy to give up control. I had to work
on myself: do not read every line, do not try to make the code perfect, and think about the code less and less.

On the internet everybody already makes GTA 6 with one prompt :) But I wanted to understand how to work on a project
step by step, only as a product manager or a game designer, without going into technical details. I say what the result
should be, not how to implement it.

I also wanted to check it myself: is it really possible to port a project to another language, improve the architecture
and the performance? Or can only the Anthropic team do this?

## How it started: the web version

I started with a web version because it is the fastest way to iterate. You don't need to build or install anything, and
you see every change in a few seconds.

On the first day I had a 2D prototype on PixiJS, similar to the old GTA games. By the end of the day it was an island
with a generated city, day and night, a thunderstorm and a map. Soon I could get into a car and drive. Probably this was
the right moment to write a post. But it was not a game yet.

Then I replaced PixiJS with Three.js, and the game became real 3D. Before that, the 3D was fake: it was sprite stacking,
many flat sprites one on top of another. Then traffic, shooting, chases and missions were added. But where did the 550
commits of the web version go? It is easier to see from a piece of the history like this:

```text
14:33  Lower camera pitch in flight
14:41  Raise camera pitch on the rise, lower it on the fall
14:43  Slower camera pitch return after a fall
14:45  Return camera pitch to base on the fall
14:48  Lower camera pitch on the rise
14:49  Camera pitch shift by jump kind
14:51  Interpolate camera jump pitch across jump kinds
```

This is 18 minutes of work on one thing: the camera pitch in a jump. And the problem was not in the model. I did not
know what I wanted until I jumped and looked at it. The project mostly consists of such micro-decisions. I think they
are exactly the difference between a game and a one-shot demo made with one prompt.

## I played, the agent worked

The agent worked on a Mac, and I played on a Windows laptop which is about ten years old. They were connected through my
home Wi-Fi. The agent changes the code and starts the server. I refresh the tab, play and say what is wrong.

Before, I could not have a setup like this. I had to configure everything and write temporary tools for it, and I never
had enough time. Now it is simple: you ask the agent, and in 5 minutes everything works.

On a weak laptop you immediately see problems that you don't notice on a Mac. On the Mac the web version had 120 fps,
and on the laptop it had about 10 fps at the beginning. To fix this, the game sent statistics to the server log on the
Mac every two seconds. I just drove around the city, and the agent read the numbers from my laptop and decided what to
optimize next. This way we got to 60 fps.

I did not write code at all, and I was in the role of a game designer all the time. I said what I wanted, looked at the
result and corrected it until I was happy.

## Migration to Defold

I wanted to build the same game for all platforms. So in November I moved it to Defold, and the code from JavaScript to
Lua. For now it supports Windows and macOS. The migration took 19 days and 490 commits. On the same old laptop the new
version had 60 fps from the start.

I did the migration in a different way than the web version. In the web version the architecture appeared during the
work, and I learned from its mistakes. This time I first worked on the principles and the structure of the project, and
only after that I let the agent implement it. We separated the game rules from the engine, and moved rendering and sound
separately. For each of the 111 features we wrote down where to stand, what to press and what should happen.

This stage was semi-automatic, unlike the rest of the work. After our interactive sessions the agent created GitHub
issues, and then it mostly worked on them by itself with `/goal`. It ported features, pressed keys in the running game
and checked the result. In one week it ported all 111 features. On the busiest day 43 pull requests were merged.

I think it worked because the game already existed. All the micro-decisions were already made in the web version, and
the agent did not need to ask me how the camera should move in a jump.

## The result

One-shot shows well what the model can do, but it says almost nothing about how to make a product with it. After the
demo, everything depends on the number of micro-decisions, and you have to make them yourself. The bottleneck in this
process was me. The agent can merge 43 changes in one day, but to play the game and understand if it became better is
much harder.

Opus 5.5 passed my test: after a thousand commits I can still work on the project normally. And not only Anthropic can
port a project to another language. For me it took 19 days. Now the game has two islands, 15 cars and one mission, so it
is still far from finished.

But my daughter (she is 5) and I sometimes already can't stop playing it. She doesn't need missions, we invent small
challenges ourselves: drive to a point with the navigator, or jump from roof to roof on the skyscrapers. For me this is
the best sign that it is already a game, not a demo.
