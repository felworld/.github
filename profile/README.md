# Felworld

Felworld is a tech demo: a persistent MMO world populated by AI "players" —
a mixture of LLM agents and classical game AI — that quest, group, trade,
banter, and fight alongside (and against) you. It replicates the feeling of
playing an MMORPG in a mostly single-player context, and doubles as a
testbed for agentic LLM behaviour embedded in a live game loop.

Start at **[felworld/azerothcore](https://github.com/felworld/azerothcore)** —
the server core and container setup, with setup instructions and a
[FEATURES.md](https://github.com/felworld/azerothcore/blob/main/FEATURES.md)
tour of what we've changed.

## The repos

| Repo | Forked from | What it is |
| ---- | ----------- | ---------- |
| [azerothcore](https://github.com/felworld/azerothcore) | [mod-playerbots/azerothcore-wotlk](https://github.com/mod-playerbots/azerothcore-wotlk) | Server core, container setup, gameplay tweaks |
| [mod-playerbots](https://github.com/felworld/mod-playerbots) | [mod-playerbots/mod-playerbots](https://github.com/mod-playerbots/mod-playerbots) | The playerbots themselves |
| [mod-llm](https://github.com/felworld/mod-llm) | — | Agentic LLM-driven bots (tool-call architecture, vLLM) |
| [mod-ah-bot-plus](https://github.com/felworld/mod-ah-bot-plus) | [NathanHandley/mod-ah-bot-plus](https://github.com/NathanHandley/mod-ah-bot-plus) | Stocks and trades on the auction house |
| [configs](https://github.com/felworld/configs) | — | Our playtested server configs |
| [mod-ollama-chat](https://github.com/felworld/mod-ollama-chat) | [DustinHendrickson/mod-ollama-chat](https://github.com/DustinHendrickson/mod-ollama-chat) | mod-llm's predecessor; kept for reference |

The modules and configs are wired into the core repo as git submodules, so
`git clone --recurse-submodules https://github.com/felworld/azerothcore`
gets you everything.

Felworld is a non-commercial research and educational project. These repos
contain no game client, no client assets, and no proprietary Blizzard
Entertainment code. Felworld is not affiliated with or endorsed by
Blizzard Entertainment.
