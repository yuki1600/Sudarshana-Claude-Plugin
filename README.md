# Sudarshana for Claude

This plugin lets you ask Claude about Jyotisha and have the answers come from Sudarshana's own calculations. Claude does
the reading and explaining. Sudarshana does every calculation, with your own settings, and reads your saved charts,
your Predictions facts and the classical texts.

The plugin has two parts:

- **An MCP server.** This is the Sudarshana site, at `https://sudarshana.si/mcp`, signed in as you. It offers 34
  read-only tools: charts and places, the grahas and bhavas, strengths, dasas, transits, Tajaka and the other cast
  charts, matching, panchanga, muhurta, festivals, the classics, and a catch-all that runs any other calculation in the
  app. It also offers four prompts: `reading`, `year_ahead`, `compatibility` and `today`.
- **The jyotisha skill.** It tells Claude how to find the chart, which tools a question needs, and how to give a
  reading.

## Before you start

You need a Sudarshana account at https://sudarshana.si. The first time Claude connects, it opens the site: sign in as you
always do (Google, Microsoft or your password), then press Allow. Claude then works as your account alone: your charts
and your settings (Pushya Paksha unless you changed it), never anyone else's. Sign out everywhere (Settings > Account),
or a new password, ends its access; connect again to get it back.

## Add it to Claude (web, phone and Desktop)

1. In Claude, go to Settings, then Connectors, then Add custom connector.
2. Name it Sudarshana and give the URL `https://sudarshana.si/mcp`. Leave the advanced settings empty.
3. Press Connect, sign in to Sudarshana and press Allow.
4. In a chat, turn Sudarshana on from the tools menu.

To add the skill too, add the plugin from its repository, `https://github.com/yuki1600/sudarshana-claude-plugin`
(in Claude: Customize, then Plugins, then Add). Or upload it: zip this folder's contents (from the repo root:
`cd plugin && zip -r ../sudarshana-plugin.zip . -x '.*DS_Store'`), then in Claude go to Customize, then Plugins,
then Add, then Upload plugin, and drop the zip. The plugin brings its own Sudarshana connection: if it shows next to the
custom connector above, keep one, so Claude doesn't see every tool twice.

## Install it in Claude Code

1. Run:

   ```
   /plugin marketplace add yuki1600/sudarshana-claude-plugin
   /plugin install sudarshana@sudarshana
   ```

   Or, from the Sudarshana repo's folder:

   ```
   /plugin marketplace add ./plugin
   /plugin install sudarshana@sudarshana
   ```

   From anywhere else, give the folder's full path in place of `./plugin`.
2. Restart Claude Code if it asks you to.
3. Run `/mcp`, pick `sudarshana` and sign in. It should then show as connected.

To try a change to the plugin without installing it, start Claude Code with `claude --plugin-dir ./plugin`.

After that, ask in plain words. When something would change the answer and is unclear (which chart, a birth time or
place, what you want to know, over what span), Claude asks you first rather than guessing. For example:
- "What does my chart say about career?"
- "Open Albert's chart and tell me when Saturn's transit over his Moon ends."
- "Cast a chart for 12 April 1990, 2:35 pm, Chennai, and read the 7th house."
- "What is today's panchanga?"
- "Find a good day for a housewarming in March."

## Charts

- "My chart" or "this chart" is the chart open in the Sudarshana app, as its birth chart. A chart cast from it on screen
  (a Tajaka year, a transit …) is used when you ask about that.
- Any saved chart can be named directly: "Mom", "Albert".
- A chart Claude casts gets a short reference such as `c-3f9a2b71c0`, which keeps working in later questions.

Other MCP clients connect to the same URL. It uses the Streamable HTTP transport and OAuth sign-in. On the Mac that runs
the app, `http://127.0.0.1:8000/mcp` also answers without a sign-in, as the owner's account.

## What leaves Sudarshana

Every tool only reads, but `save_chart`: when you ask, it adds a chart to your saved charts under a new name. It
refuses a name already saved, and no tool changes or deletes anything. Whatever a tool returns goes to the company
behind the AI client you use, for example Anthropic for Claude. That includes your charts' names, birth details,
notes and Predictions facts.
