# Deal Watcher — agent skill

An agent skill for researching deal sources and building a continuous product or price watcher with alerts, deduplication, reminders, and acknowledgment. It grew out of a PS5 Slim watcher that followed X accounts and Telegram channels, but supports other products, markets, and delivery methods.

**The skill guides an agent to build a watcher in the user's environment.** It does not host a service or ship with accounts, tokens, or a fixed source list. Each setup requires current source research and configuration.

## Install

For agents that support `SKILL.md` skills, copy this repository to their skills directory and reload the agent. For agents without automatic skill discovery, provide [SKILL.md](SKILL.md) as task instructions and include [implementation notes](references/implementation.md) when the task needs them. Installation paths differ by agent.

## Use

Example requests:

> Use the deal-watcher skill to track PS5 Slim offers in Brazil. Alert me on Telegram below R$ 3,000, checking every five minutes.

> Track flights from New York to Los Angeles for June. Email me when a round trip drops below $300.

The agent should research accessible sources, implement the watcher, test delivery, and explain the limits of the chosen runtime. Ask the agent to stop the watcher when you are done; the skill includes disabling automatic startup.

## Privacy

Never publish bot tokens, chat IDs, message logs, screenshots with credentials, or personal configuration files. If a token was exposed, revoke it at the provider and configure the replacement in the watcher.

## License

MIT. See [LICENSE](LICENSE).
