---
name: deal-watcher
description: Research deal sources and build or update a continuous product or price watcher with alerts, filtering, and acknowledgment. Use when someone wants ongoing deal notifications, not a one-time price lookup.
---

# Monitor deals

Turn the request into a watcher that actually runs in the available environment. Resolve only details that cannot be inferred: product and acceptable variants, alert condition, delivery channel, and check interval. Follow preferences already given by the user.

1. Research current sources for the product and region. Confirm recent activity and test programmatic access before including a source. Search results alone do not prove that a watcher can read it continuously. Consider retailer alerts, deal communities, feeds, and relevant social channels; do not assume one platform dominates every market.
2. Choose a runtime that meets the requested latency. A local process depends on the computer being awake and online. Disclose reliance on third-party feeds or social mirrors and record source failures.
3. Filter for the actual product and variants; deduplicate by stable post or listing ID; persist state; and establish an initial baseline without alerting on old posts. Include price, coupon, payment condition, and purchase link when available. Treat advertised prices as unverified until checkout.
4. Configure the chosen delivery channel and send a real test message. Keep credentials out of code and version control. For Telegram reply acknowledgment, use a dedicated bot or an integration that forwards replies; another `getUpdates` consumer can intercept them.
5. If requested, add repeated alerts until acknowledgment and periodic no-deal status messages. Verify that a reply stops reminders and that no-deal periods do not produce false offers.
6. Activate the schedule, verify a complete run, and provide stop instructions. If the user buys the item or asks to stop, disable both the running process and automatic startup.

For technical choices and observed pitfalls with Telegram, social feeds, and macOS, read [references/implementation.md](references/implementation.md) only when relevant.
