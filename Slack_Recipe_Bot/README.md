# Week 3 Day 4: n8n Slack Recipe Bot

Type a recipe name in Slack, and the bot replies in the same channel with the ingredients and products you need.

## Workflow
```
Slack Trigger → Ignore Bot Messages → Get Recipe Name → Basic LLM Chain (+ OpenAI) → Format for Slack → Slack Reply
```

| Node | What it does |
|---|---|
| Slack Trigger | Starts when someone posts in the channel |
| Ignore Bot Messages | Stops the bot from answering its own replies (no endless loop) |
| Get Recipe Name | Saves the message text as `recipe` |
| Find Ingredients | Basic LLM Chain asks the AI for the shopping list |
| Format for Slack | Adds a bold title so the reply looks neat |
| Reply in Slack | Posts the list back in the same channel |

## Example
> **Me:** chicken biryani
>
> **Bot:** *Shopping list for chicken biryani*
> • Basmati rice: 2 cups
> • Chicken: 500 g
> • Onions: 3 large
> • Yogurt: 1 cup
> • Biryani masala: 2 tbsp
> • ...

## How to use it
1. Create a Slack app, add the bot to your channel, and connect it in n8n.
2. Import `Slack_Recipe_Bot.json` (**Workflows → Import from File**).
3. In **Slack Trigger**, paste your channel ID. Add your OpenAI key in **OpenAI Chat Model**.
4. Activate the workflow and type a recipe name in the channel.

## What I learned
A bot's own message also triggers the workflow. Without the filter it would keep replying to itself.
