# Implementation notes

## Sources

- Public Telegram channels may expose recent posts at `https://t.me/s/<channel>`. Check that the page is current and that the parser captures text, links, and the `data-post` ID. The page shows a limited window; busy channels can require a shorter check interval or another source.
- X may require API access. Public RSS mirrors can work, but they are third-party services that may lag, block requests, or disappear. Test the live feed and monitor errors. Never use web search results as a runtime feed.
- Match sources to the market. US shoppers may use deal communities with native alerts such as Slickdeals; other regions have different communities and channels. Validate current availability rather than hardcoding Brazil-specific sources.
- Prefer sources with usable purchase links and clear region, currency, and seller information. When the user wants a console, filter out games and accessories.

## Telegram delivery and acknowledgment

- `sendMessage` needs a bot token and chat ID. The user must message the bot first, usually with `/start`.
- Treat bot tokens as secrets. Collect them through local or secure input and store them with restricted access. Never publish tokens, chat IDs, message logs, or personal screenshots.
- To stop reminders on reply, consume `getUpdates` with a persisted offset and check the sender's chat ID. `getUpdates` and webhooks are mutually exclusive. A bot already used by another service may consume the replies; use a dedicated bot without disrupting the existing one.
- Send the first alert when the offer is detected. Persist successful delivery; retry failed sends. Batch pending offers into one reminder per interval when that prevents excessive notifications. A user reply should clear the pending reminders.
- Keep no-deal heartbeat timing separate from offer checks. A heartbeat is redundant while unacknowledged offers are already generating reminders.

## Runtime and shutdown

- On macOS, a user `launchd` agent with `StartInterval` can run periodic checks while the machine is awake and online. For around-the-clock monitoring, use an always-on environment selected by the user.
- On the first run, record current IDs without alerting. On later runs, compare IDs and retain a bounded history. Save state atomically to reduce duplicates or loss after a crash.
- To stop on macOS, unload the job and disable or remove its file in `~/Library/LaunchAgents` so it does not restart at login. Keep code and history unless the user asks to delete them.
