# mumo — Grok Build plugin

**Deliberate with Claude, GPT, Gemini, DeepSeek and more in Grok Build. Run a panel where each model answers in full and reacts to the others' claims, or ask one model for a second opinion.**

Claude, GPT, Gemini, Grok, DeepSeek, Kimi, and more, in parallel. Each model answers in full and then reacts to the others' claims in its own words — typed cross-model reactions, not a merged verdict — for architecture, plan review, pricing, and strategy calls worth checking across labs.

Grok Build was formerly Cursor; this is the same plugin under the app's new name. The app kept Cursor's install link and its `~/.cursor` folders, so those names still appear below.

---

![Grok Build agent invokes the mumo panel via MCP](https://github.com/mumo-chat/mumo-grok-build/raw/main/assets/screenshot-cursor-invocation.png)

*Invoke mumo from Grok Build's agent chat — the agent routes through MCP, convenes the panel, and returns the models' synthesis inside Grok Build.*

![The models' reactions in mumo — what every model agreed on, challenged, or flagged for deeper exploration](https://github.com/mumo-chat/mumo-grok-build/raw/main/assets/screenshot-claim-map.png)

*The models' reactions at [mumo.chat](https://mumo.chat) — each contested statement plus every model's reaction (keep, challenge, explore, core, shift). Not a consensus answer; the structure underneath it.*

![A multi-round mumo session carrying context forward across rounds](https://github.com/mumo-chat/mumo-grok-build/raw/main/assets/screenshot-rounds.png)

*Context carries forward automatically — add follow-up rounds until you have what you need, without re-pasting anything.*

---

## What's in the box

- **MCP server** — `mcp.json` points Grok Build at `https://mumo.chat/api/mcp/oauth`, connected with a browser sign-in. Tools: `create_deliberation`, `ask_a_model`, `wait_for_round`, `append_round`, `get_session`, `share_session`, `list_sessions`, `list_models`, `get_credit`.
- **Auto-triggering skill** — `skills/mumo/SKILL.md` tells the agent *when* to reach for the panel (architecture tradeoffs, plan reviews, contested decisions)
- **Grok Build rule** — `rules/mumo.mdc` reinforces routing on contested decisions

## Install

### In the Grok Build app

**1. Install the plugin.** Open **Customize**, click **+ Add** and choose **From GitHub Repository**. Paste `https://github.com/mumo-chat/mumo-grok-build` into **Repository** and click **Import**. Then type `mumo` in the search box at the top of Customize and click **Add** on the result. The app installs the MCP server, the skill and the rule.

**2. Sign in.** The same search now lists the `mumo` server, marked **Needs Authentication**. Click **Sign In**; your browser opens to **Connect your mumo account**. Sign in to mumo if asked (or create an account; every account gets free credit each month), click **Continue**, then **Allow access**. When your browser asks **Open Grok Build?**, accept. The `mumo` server then shows green with its tools enabled.

### In the Grok Build CLI

**1. Install the plugin.** Type `/plugins`. On the **Plugins** tab, press **a**, paste `https://github.com/mumo-chat/mumo-grok-build` as the **Source** and press **Enter**. The CLI installs the MCP server and the skill.

**2. Sign in.** In the same panel, press **Tab** until **MCP Servers** is selected. Move down to `mumo`, which reads **needs sign-in**, and press **i**; your browser opens to **Connect your mumo account**. Sign in to mumo if asked, click **Continue**, then **Allow access**. When the page reads **Signed in.**, go back to your terminal. The `mumo` server now reads **ready**.

### About the sign-in screens

The consent screen still calls the app Cursor, and the pages name `www.cursor.com` or an address on this computer (`localhost`) as where you are sent next. Both are Grok Build, which still signs in under its old name.

To disconnect later, remove the connection under **Settings → API Keys → Connected apps** at [mumo.chat/settings/api-keys](https://mumo.chat/settings/api-keys).

### Only want the server?

To add the mumo tools without the skill and rule, click **Add to Grok Build** at [mumo.chat/install/grok-build](https://mumo.chat/install/grok-build), or merge this entry into `~/.cursor/mcp.json` by hand, then sign in as above. Skip this if you installed the plugin.

```json
{
  "mcpServers": {
    "mumo": { "url": "https://mumo.chat/api/mcp/oauth" }
  }
}
```

### Using an API key instead

The plugin does not use an API key. For an unattended run or a machine with no browser, without the plugin, follow the key section of [mumo.chat/install/grok-build](https://mumo.chat/install/grok-build).

## Endpoints, sign-in and data use

- **Endpoint.** The plugin connects to one server: `https://mumo.chat/api/mcp/oauth`. It contacts nothing else.
- **Sign-in.** A browser sign-in (OAuth) to your mumo account. The plugin ships no secret and asks for none; no key or token is stored in this repository or in the plugin's files.
- **What is sent.** Your prompt, and any reference text the agent attaches, go to mumo and on to the models seated for that round.
- **Data use.** Sessions created or continued through the API or MCP are not used for Platform Improvement or Dataset Contribution. Those two choices apply only to sessions started in mumo's web app.
- **Availability.** mumo is available in the United States and Canada, excluding Quebec.
- **Policies.** [Privacy Policy](https://mumo.chat/legal/privacy) · [Terms of Service](https://mumo.chat/legal/terms)

Full walkthrough: [mumo.chat/install/grok-build](https://mumo.chat/install/grok-build).

## Using the panel

**Name `mumo` explicitly in your prompt.** The plugin ships a Grok Build rule + an auto-triggering skill that keep the panel available to the agent on every conversation, but Grok Build's rule system treats both as soft priors. Two things go wrong without explicit naming:

1. The agent may answer directly rather than route to mumo at all.
2. Even when it does route out, vague phrasings like "ask a panel" or "what do different models think" may resolve to a generic response or a different tool — not this MCP server.

**Reliable invocations** (the word `mumo` is what makes the routing stick):

- "Ask mumo about…"
- "Run this by a mumo panel"
- "Get me a second opinion from mumo on…"
- "What does mumo think about…"

For the agent's decision criteria (what should go through mumo vs. what shouldn't), see [`skills/mumo/SKILL.md`](skills/mumo/SKILL.md).

### Try it first

> Use mumo to ask Claude and GPT: Postgres or MongoDB for a new SaaS app? Show me where they agree and disagree, then give me your recommendation.

That runs a two-model round: Claude and GPT each answer in full, then react to the other's claims, and Grok Build tells you where they agree and disagree. A result coming back also confirms your sign-in worked. It uses a little of your free monthly credit. To see which models your plan includes first, ask mumo to list available models; that call is free.

### Use it on your own work

With a project open, let Grok Build pick the question:

> Pick one open decision in this project and use mumo to get Claude and GPT's take on it. Tell me which decision you picked, where they agree and disagree, and what you would do.

Or put its own read of your project in front of two other models:

> Summarize what we're building and the biggest architectural risk you see, then use mumo to have Claude and GPT challenge your take.

For a quick second opinion from one model:

> Ask mumo what GPT thinks of this plan.

You can stop after the first round, or `append_round` with your own typed reactions (KEEP / EXPLORE / CHALLENGE / CORE / SHIFT) to steer further.

See [mumo.chat/install/grok-build](https://mumo.chat/install/grok-build) for the install guide and [mumo.chat/docs/mcp](https://mumo.chat/docs/mcp) for the tool reference. The canonical trigger language lives in [`skills/mumo/SKILL.md`](skills/mumo/SKILL.md).

## Links

- Product — https://mumo.chat
- Install guide — https://mumo.chat/install/grok-build
- MCP reference — https://mumo.chat/docs/mcp
- REST API — https://mumo.chat/docs/api
- Issues — https://github.com/mumo-chat/mumo-grok-build/issues

## License

MIT
