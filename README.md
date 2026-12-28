# Funraise Taiwan Real Estate — Claude plugin

Ask Claude about Taiwan real estate and get answers from Funraise data. Type `/funraise` followed by your question, and Claude answers with the Funraise connector: actual transaction prices for sales, rentals and presales, office buildings, cadastral parcels and zoning, urban renewal areas, industrial parks, land readjustment zones, and the company registry. You can ask in Traditional Chinese or English.

在 Claude 裡輸入 `/funraise` 加上問題，Claude 就會用 Funraise 的資料回答：實價登錄（買賣／租賃／預售）、商辦大樓、地籍與使用分區、都市更新、產業園區、市地重劃、公司登記等。

## What's inside

| File | Purpose |
|---|---|
| `skills/funraise/SKILL.md` | The `/funraise` skill: how Claude picks data sources, reads tool schemas, and interprets responses |
| `skills/funraise/references/data-sources.md` | Data source reference that Claude reads when it needs to choose one |
| `skills/list-recipes/SKILL.md` | The `/list-recipes` skill: lists the personal recipes you saved, lets you pick one, and runs it with new inputs. The steps Claude follows to run a recipe and report back are written in this file |
| `skills/save-recipe/SKILL.md` | The `/save-recipe` skill: saves the workflow from this conversation as a Funraise recipe, to your personal recipes or a team's, as a new recipe or a new version of an existing one |
| `.mcp.json` | The Funraise connector configuration |

## Getting started

1. Add the plugin from **Customize > Plugins** in Claude.
2. **Connect the connector. Adding the plugin does not do this for you.** The connector starts as *Not added*: open the plugin's **Connectors** tab, press **Connect** on `funraise`, and sign in with Google or Microsoft. New accounts complete a short profile on first sign-in (currently in Traditional Chinese) and are then returned to the authorization page automatically. A personal account includes a free trial of 300 tool executions per month.
3. In a chat, type `/`, choose `funraise`, and write your question. For example:
   `/funraise What was the average unit price of office transactions in Xinyi District in 2025?`

If Claude says it cannot find any Funraise tools, step 2 has not been completed for that conversation.

Requirements: a Pro, Max, Team, or Enterprise plan, with **Code execution and file creation** turned on in Claude's capabilities (skills run in Claude's sandbox).

In Claude Code the same skill is `/funraise:funraise`.

### Save a workflow as a recipe

After finishing a piece of work with Funraise data, type `/save-recipe` (in Claude Code, `/funraise:save-recipe`), or just say 「把這次的做法存起來」. Claude asks where to save it — your personal recipes or one of your teams' — and whether to add a new recipe or update an existing one, shows you a summary to confirm, then saves it.

### Run a saved recipe

Type `/list-recipes` (in Claude Code, `/funraise:list-recipes`), or say 「列出我的食譜」. Claude lists the personal recipes you saved and lets you pick one. It asks for any inputs you haven't given yet, runs the recipe, and gives you the result. If the recipe left something unclear, Claude asks before changing it.

`/list-recipes` lists and runs personal recipes only. `/save-recipe` saves through the connector you choose: a personal connector saves to your personal recipes, a team connector saves to that team's recipes.

## Data and privacy

The plugin itself contains only instructions and the connector address. It runs no code and stores nothing on your device. Saved recipes are stored by Funraise.

When Claude uses the connector, your question's search parameters (such as city, district, parcel number, or company name) are sent to the Funraise connector server, operated by Funraise, which queries Funraise's data and returns the results. The recipe skills also exchange the following with the same server:

- **Listing and running a recipe** fetches the recipe you saved: its purpose, inputs, rules, steps and output format. Input values you have already given may be sent along when the recipe is fetched. If a Funraise tool used in a recipe has been renamed, the server updates the tool name or parameter in the recipe; when the version you run was updated this way, Claude tells you and asks before continuing.
- **Saving a recipe** sends the recipe's name, purpose, steps, rules, output format, and the inputs with example values from this conversation. It can also include a short paraphrase of the requests that shaped the recipe. Claude shows you a summary, including any paraphrase, and saves only after you agree. Recipes saved to a team are visible to that team.
- **After a run**, Claude reports whether the run succeeded, roughly how many tool calls it took, how many unclear points were written into the recipe, and a description of any that were not.

Signing in to the connector is handled by Funraise's OAuth server. Some optional data sources (property transcripts) can incur charges; the skill always asks for your explicit confirmation before running one.

The privacy policy is linked from this plugin's directory listing.

## Support

See the Funraise website linked from this plugin's directory listing.

## License

Apache-2.0. See [LICENSE](LICENSE).
