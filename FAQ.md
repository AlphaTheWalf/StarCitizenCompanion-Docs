# Common questions

[Back to the docs](README.md)

## Where do I start?

Run `/start` for a short introduction, or `/menu` to pick a task. **Ops & community** helps you join or plan a session; **Ships**, **Trade**, and **Crafting** are useful for browsing on your own. You don't need to learn the whole command list.

## Do I need a website?

Most features work in Discord. Optional Citizen iD linking opens a sign-in page. My private dashboard is for maintaining SCC; you don't need it to use SCC or manage it in your server.

## What does account linking do?

Citizen iD connects your verified RSI identity to the Discord account linked there. You can choose to show that RSI handle on crew boards. It doesn't link chat channels to the game, read your conversations, control gameplay, or automatically assign roles. `/reference` → **Public profiles → Public citizen profile** is a public profile lookup, not identity verification.

## Why is a ship price in Euros?

It's a real-money pledge price, shown separately from in-game aUEC. Choose USD, EUR, GBP, or hide pledge prices in **Settings**. If the source doesn't have your chosen currency, SCC labels the currency it does have.

## Can other people see my commands?

Game lookups are public by default unless your personal or server reply preference says otherwise. Use **Settings** to choose private or public ordinary results. Identity, settings, reports, and reminders stay private. Crew and rescue boards are shared in their channel. This setting controls SCC's replies; Discord controls how the command itself is displayed.

## Can someone else use my menu?

Personal menus are yours, even when public. Others can open their own with `/menu` or the shared hub. Crew and support boards have shared controls for eligible members.

## Why did my menu disappear or its buttons stop working?

Controls stay active for four hours, and results remain after they expire or SCC restarts. **Done** removes controls immediately; **Close** deletes the result. Open `/menu` or the relevant folder to browse again. Discord may dismiss private replies, so use public results if you need them in channel history. Shared hubs and crew or support boards stay available across restarts, but SCC needs to be online and have channel access.

## Can SCC find a player selling an item?

Yes. Look up a weapon or material with `/find`, or explore an ingredient from a recipe. Open **UEX marketplace** to search sellers or buyers and filter by price, quality, location, currency, and unit. Open the listing on UEX to contact the trader. Listings may be cached for five minutes, and reported stock and prices can change.

## Why are old menus still in the channel?

Menus reuse their reply while you browse, then keep the result when controls expire. **Close** removes it; **Done** leaves it without controls. Shared hubs and crew or support boards are meant to stay.

## How often does the data update?

It depends on the source. Check the date and game version on a result; cached information may still appear during a provider outage. Use `/help` → **Feedback → Report incorrect game data** if something looks wrong so I can check it. I can also refresh sources with `/server` → **Maintenance → Refresh source data**.

## Can SCC see my Discord status?

No. SCC doesn't monitor members' online, idle, or Do not disturb status. I can change SCC's own status and activity. Discord's [Streamer Mode](https://support.discord.com/hc/en-us/articles/218485407-Streamer-Mode-101) is a setting in your Discord app.

## Is everything translated?

Main navigation, setup and reply choices support ten languages. Some folder labels, command descriptions, forms and explanations still use English. Your personal language setting takes priority over the server's setting, with your Discord language used as a fallback.

## Where do my reports go?

I receive and review `/help` → **Feedback → Report a bug**, `/help` → **Feedback → Suggest an idea**, and `/help` → **Feedback → Report incorrect game data** privately. They aren't automatically posted to GitHub. Before I forward a report to a private repository, I review it and can remove sensitive details. GitHub issues you open yourself here are public.

## How do I remove my data?

Use `/settings` → **Identity → Unlink Citizen iD** to remove the saved account connection and display permissions. Revoking SCC in Citizen iD alone doesn't delete the connection already saved by SCC. For other access, correction, or removal requests, [email me](mailto:AlphaTheWalf@gmail.com). Please keep private details out of public issues. See the [privacy policy](PRIVACY_POLICY.md).

## Where did the cargo and other shortcuts go?

Open `/ship` for cargo capacity, container compatibility, ship comparisons, dealerships and fuel. `/commodity` brings materials, buy/sell prices and mining views together. `/trade` holds route planning, calculations and filters. Item search and item shops are in `/find`. I kept the underlying tools and moved their entry points into these folders.
