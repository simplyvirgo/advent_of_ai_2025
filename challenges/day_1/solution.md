# Day 1: The Fortune Teller's Tent ⛄️
https://adventofai.dev/challenges/1

## Overview

For this challenge, I decided to try creating a recipe for goose and slash commands for claude and opencode. The thing I wanted to learn here was how to create and package a reusable prompt that can take a parameter. While running the slash commands from claude and opencode via CLI proved to be too annoying to try, goose recipes worked just fine, although it was quite verbose.

## Goose

Goose generated the best recipe out of the three because of how complete it was in what was practically a zero-shot prompt. Sure, I already interrogated goose in a different session to figure out how to use the tool and what it's capabilities are, but it was still a surprise that it generated a good recipe on the first try, without me needing to give it further input.

### Commentary on Recipes

I like how structured the recipe was. There was a section for configuring the prompt, the model + provider, temperature, and even the parameters that were possible. You can definitely see that goose is put a lot more effort in making recipes compared to slash commands.

```bash
goose run --recipe challenges/day_1/goose/fortune.yaml --params mood=grumpy
```

## Claude Code

I would say claude code's sole redeeming factor this round was the `claude-code-guide` skill or agent that was recently added. It definitely made it easier to lookup what was possible with slash commands. Sadly this was mildly disappointing because the fortune it keeps generating is so lack luster compared to the other two. Plus, even if all of them were using the same models underneath to generate their respective prompts, claude code felt the most inept at writing this kind of slash command.

Slash commands were also a bit underwhelming in terms of what you can do with it. You can set a model, use parameters, and that's it. Maybe underwhelming is too strong of a word, but it's really just simple. That's all it does. You can add `allowed-tools`, `argument-hint`, `description`, and `disable-model-invocation` as additional options, but nothing more.

the slash command is:  `.claude/commands/fortune.md`

```
/fortune grumpy
```

## opencode

The story with opencode is almost similar to Claude Code, but it has more to offer as far as slash command configurations are concerned. The core difference is the addition of the `subtask` and `agent` options.

The `subtask` option allows you to set whether to run the slash command in the background or not. Running it as a subtask makes it so that only the final output of the slash command is shown.

The `agent` option allows you to set the agent that will be used to run the command. Agents are how you restrict tool access/permissions for slash commands in opencode so if you want a restricted slash command, then adding a restricted agent is likely the way to go.

the slash command is: `.opencode/command/fortune.md`

```
/fortune grumpy
```
