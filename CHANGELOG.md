# SCC updates

[Back to the docs](README.md)

## 3.14.8 - January 1, 2027

- The support link now says it came from SCC, so I can see how many visits come from here. It doesn’t include anything about who clicked it.

## 3.14.7 - January 1, 2027

- The support link in `/help` now opens my tip jar on Fourthwall instead of Ko-fi. Tips are optional, and every feature stays free.

## 3.14.6 - December 31, 2026

- Added a Ko-fi link to `/help` for anyone who’d like to support SCC. It’s optional, and every feature stays free.

## 3.14.5 - December 31, 2026

- Fixed **Refinery methods** failing whenever you picked or typed a method.
- Fixed **Report incorrect game data**, which wasn’t saving reports. If you sent one before this update, I didn’t get it, so please send it again.
- Mining suggestions no longer list armor, supplies and other things you can’t mine or harvest.
- Fixed Simplified characters showing up in the Traditional Chinese text. A native speaker hasn’t checked it, so please tell me if anything reads oddly.

## 3.14.4 - December 31, 2026

- `/find` now suggests items, ships, places and missions as soon as you open it, before you type anything.
- Fixed the first `/find` suggestions after a restart sometimes being too slow for Discord to show.
- Removed placeholder names from the mission and mining suggestions, and repeated names from the mining laser list.
- Missions and recipes that share a name now show what makes them different.

## 3.14.3 - December 31, 2026

- Missions now show what they pay, the blueprints they can give you and the chance of getting one, what you need first, and any time limit or cooldown. Pick a blueprint from the list to open its recipe.
- Fixed mission rewards showing raw IDs and links instead of a clean list, and pay not showing at all.
- Recipes now list the missions that reward them together, and you can open those missions from the same list.
- Added a **Blueprint rewards** filter to `/reference` → **Missions → Find a mission**. Browsing skips missions marked as unreleased.
- Rewrote `/help` in all ten languages. It’s shorter and only mentions commands that exist now. I wrote the translations without a native speaker checking them, so please tell me through `/help` → **Feedback → Report a bug** if anything reads oddly.

## 3.14.2 - December 31, 2026

- Replaced the long dashes in menus, help and lookups with colons, commas and plain hyphens, in every language. Nothing about how commands work has changed.

## 3.14.1 - December 31, 2026

- Fixed RSI status updates getting stuck in a retry loop when SCC loses access to a channel. SCC now skips that change and tries again at the next one, so updates resume once access is restored.
- Added `/find` to the examples in `/start` and the new-server welcome card.

## 3.14.0 - December 30, 2026

- Added `/find`, one search for items, commodities, recipes, ships, places and missions. Suggestions appear as you type and say what each match is. An exact name opens its result directly; anything else gives you a list to pick from, and close spellings are suggested when nothing matches.
- Moved item search out of `/craft`. The `item` option is gone, and **Search items** and **Item shops** are now in `/find`. `/craft` keeps blueprints, planning and inventory, with **Plan materials** as a quick button.
- `/find` matches names, not categories, so searching “quantum drive” won’t list every quantum drive yet.

## 3.13.0 - November 23, 2026

- `/start` now offers the **Post RSI status updates here** button too, so servers that already had SCC can switch on official outage and recovery updates. Only members with **Manage Server** see it, in a channel where SCC can post and the updates aren’t already on.

## 3.12.1 - November 23, 2026

- Corrected the replies to the new status button. They now give the real menu path: `/server` → **Service alerts → Subscribe to RSI status** or **Stop status notifications**.

## 3.12.0 - November 23, 2026

- Added an optional **Post RSI status updates here** button to the welcome card. Someone with **Manage Server** can press it to get official RSI outages and recoveries in that channel. Nothing is switched on until then.
- The card, button and replies are available in French, German and Russian. I wrote these translations without a native speaker checking them, so please tell me if anything reads oddly.

## 3.11.2 - November 21, 2026

- Fixed the health check change from 3.11.1, which didn’t fully work on the live site.

## 3.11.1 - November 21, 2026

- Reduced what my private dashboard’s public address shows to people who aren’t signed in. Nothing changes in Discord.

## 3.11.0 - November 19, 2026

- Added anonymous counters of which menu buttons, forms and sections get used, so I can see which features people use and which to improve or retire. They store only the day, the server ID, the internal name of the control, the Discord language and a count. They never store who pressed something, what was typed or chosen, or message contents.
- Server managers can turn this off, along with the existing command totals, in `/server` → **Usage → Usage recording preference**. The counts are removed with a server's other data 30 days after SCC leaves it, and after 180 days either way.
- `/server` → **Usage → Server usage** now also lists the busiest menu controls for your server.

## 3.10.1 - November 18, 2026

- Translated the `/start` introduction, including its buttons, and the new welcome card into French, German and Russian. If your SCC or Discord language is one of these you now see the introduction in it, and a new server gets the welcome in its preferred language. Other languages still show English for now.
- I wrote these translations without a native speaker checking them. If anything reads oddly, please tell me through `/help` → **Feedback → Report a bug**.

## 3.10.0 - November 18, 2026

- Added a welcome card for newly added servers. When SCC joins a server it posts one short message in that server’s system channel, if it is allowed to post there. It says how to start with `/start`, suggests a few lookups to try, links the guide and shows where to send feedback.
- The card is never sent to servers that already have SCC, no server gets it twice within 30 days, and at most ten go out in an hour. It needs **View Channel** and **Send Messages** in the system channel, and without them SCC stays silent. With **Embed Links** it sends the full card; without it, a plain-text version.

## 3.9.0 - November 18, 2026

- Added automatic cleanup of a server’s saved data after SCC leaves it. If SCC is removed from a server, that server’s settings, inventory, crew boards, notes, earnings records and other saved data are deleted 30 days later. Inviting SCC back within that time cancels the deletion, and SCC never deletes data for a server it is still in. Older backups keep their copies until they rotate out.
- Personal data is not part of this: your preferences and linked Citizen iD stay until you remove them. There is still no single command that deletes everything about a member, so contact me for that.

## 3.8.0 - November 18, 2026

- I now get a direct message from SCC when one of its data sources has been failing long enough that its information is out of date, and another when it recovers.
- Added a safety check so a data source that suddenly returns far less than SCC already has, under half of it, can no longer replace good data with a bad refresh. I can still accept a real drop by hand.
- Added a script that clears out old update backups, and archived my one-time recovery notes and early idea list.

## 3.7.2 - November 18, 2026

- When a data source is down, SCC now waits 1, 2, 4 and then up to 10 minutes between retries instead of retrying every minute, and logs the full error once instead of at every attempt. A short outage still recovers within a few minutes.

## 3.7.1 - November 18, 2026

- Fixed the ship fallback data. StarCitizen-API changed how it delivers ships with its v2 release, and SCC’s refresh kept rejecting the new format, so that source stayed on its October 28 copy. SCC now loads the full catalog again: 257 ships, up from 237. New choices such as the Origin G12a and G12r appear, and about eighteen existing ships gain RSI listing details such as crew figures.
- Fixed my update script. A failed update now restores the previous version automatically, an update package can include a new copy of the script without breaking the update that applies it, and its checks match the current command list.

## 3.7.0 - October 17, 2026

- Added optional header inputs for blueprint and item searches, mining resources and equipment, saved activities, reference lookups and help topics. Leaving them empty still opens the GUI.
- Added /cargo as a compatibility name for /commodity, sharing its options and results. The picker now has 13 headers with no published subcommands.
- Added commodity view choices for buying, selling, mining, refining and routes. Buy shows sellers you can purchase from; sell shows buyers for your material. Choosing a view without a name opens a search prompt for that view.
- Added an Open UEX button to commodity results, using a provider URL or slug when available and the commodity list otherwise.
- Reused existing action checks and result controls. Activity suggestions and lookups remain scoped to their server, and saved reply visibility still applies.

## 3.6.5 - October 14, 2026

- Fixed ship comparisons keeping UEX’s single crew count while details used the Wiki’s min/max fields. Both views now use the same source-labelled crew display.
- Kept Wiki game data and matching RSI listing figures separate when they differ, with maximum crew distinct from a recommendation. Unspecified recommendations remain labelled as not published.
- Flagged inconsistent min/max records instead of silently sorting them into a plausible range. Partial records keep their missing values visible.
- Kept exact model and edition matching for RSI crew figures, and labelled inherited base-model figures for curated variants.

## 3.6.4 - October 14, 2026

- Fixed new searches and menu navigation inheriting the previous card’s private/public flag instead of the saved reply preference.
- Kept settings and input forms private. Visibility changes open a new result and remove the earlier card’s controls; paging through an existing result keeps its original visibility.
- Removed the extra Run step from simple item, blueprint, resource, equipment, location, mission and public-profile lookups. Choosing a match opens its results.
- Replaced generic Run labels on review forms with the action’s name. Actions that change saved data still use their review form.
- Clarified when preference changes are saved and corrected the displayed inherited game-lookup default.

## 3.6.3 - October 13, 2026

- Moved the private source and public documentation to my AlphaTheWalf GitHub account.
- Updated guide, changelog and issue links, plus the working Git remotes. The repositories kept their visibility, history and release tags.

## 3.6.2 - October 13, 2026

- Updated SCC’s web framework dependencies, configuration loader and image installer after checking published security fixes.
- Added size and field-count limits to dashboard forms so oversized submissions are rejected before parsing.
- Checked all 37 installed production Python packages with no known advisories reported, and passed 245 automated tests.

## 3.6.1 - October 13, 2026

- Fixed refinery reminders and Citizen iD linking guidance that still mentioned older commands. They now point to the current folders.
- Checked provider connections, database integrity, dashboard access restrictions and the command list.
- Added a backup guard for both supported update paths, then refreshed the encrypted recovery copy on my Windows PC.
- Archived earlier development notes and cleared temporary SCC review files and unused test images. Recovery backups remain available.

## 3.6.0 - October 13, 2026

- Made `/menu` the main hub and `/start` a short introduction with examples and menu/preferences buttons.
- Reduced Discord’s picker from 37 roots and 118 action paths to 12 callable headers, with no published subcommands.
- Moved activities, crew jobs, earnings, rescue, notes and debriefs into the Ops GUI. Mining holds refining, refinery jobs and salvage; Crafting holds recipes and inventory.
- Added Reference for locations, missions and public profiles. Settings holds personal preferences and identity; Server holds manager controls, notifications and maintenance; Help holds guides, status and feedback.
- Retained all existing actions through private detail forms, choice menus, searchable suggestions, member selectors and channel selectors. Forms expose optional details as well as required fields.
- Reused the original permission, feature, ownership and input validation checks. A submitted form cannot run twice; changing an activity clears a previously selected job.
- Kept ship, commodity and trade lookup options on their headers. Public game lookup defaults and retained results remain available.
- Updated help text, reminders and documentation to point to the folder paths, and included GUI action names in anonymous usage counts while honoring server opt-outs.

## 3.5.0 - October 13, 2026

- Added `/commodity` and a working `/menu` entry. `/ship`, `/commodity` and `/trade` open their folders when no lookup options are supplied.
- Moved overlapping ship, cargo, fuel, item-shop and trade shortcuts into folder tools. Comparisons, dealerships, container checks, calculations and advanced route filters remain available.
- Merged duplicate ship records from the providers, kept genuine editions separate and labelled previously ambiguous Best In Show entries. Autocomplete now prioritizes relevant matches.
- Put shared sources at the bottom of ship lists, kept each ship’s Wiki link beside its entry and removed repeated location names. Dealerships show their location once above the offers.
- Added commodity views for buying, selling, mining, refining and trade routes. Raw ore and refined materials keep separate price reports; prices are labelled per SCU.
- Connected recipe ingredients to those commodity views with a return to the recipe. UEX player marketplace browsing remains available.
- Made game lookups public by default while respecting saved visibility choices. Setup opens a separate public menu when preferences allow it; settings, account linking and sensitive actions remain private.
- Stopped deleting results when a menu expires or SCC restarts. Controls stay active for four hours; Close deletes the result and Done removes the controls.
- Fixed older public cards and private forms using expired original interaction tokens, and protected new controls from queued timeout updates.
- Updated the command reference and guides for the new folders and result retention.

## 3.4.3 - October 8, 2026

- Fixed **Force full refresh** skipping the Wiki's current game version. SCC now checks that version before reloading the related catalogs.
- Kept a full-refresh request queued when an automatic pass is already running. Repeated requests are combined so they don't start duplicate full refreshes.
- Added per-resource refresh failures, the last successful fetch, and when automatic refresh is due to my maintenance dashboard. The page updates while a refresh runs.
- Moved older fallback caches into a separate section so they don't look like active resources that failed to refresh. Previous data stays available during provider outages.

## 3.4.2 - October 8, 2026

- Fixed navigation buttons becoming unresponsive after a few activity changes. Quick clicks now update the same panel in order.
- Fixed private-panel Close and search-form returns. Keep result retains the current card without its controls.
- Reworded the docs in my own voice, including support, reports, maintenance, privacy, and contact details.

## 3.4.1 - October 8, 2026

- Added direct Home buttons for trade runs, item searches, and ship browsing, plus activity navigation from Help.
- Added private Settings access from result menus while keeping a public result usable.
- Kept navigation and cleanup controls available after an empty search or unavailable lookup.
- Connected community note search results to full notes and Back navigation, with access limited to the current server.
- Added pages for crew activity lists and routes back from jobs and earnings. Personal crew panels refresh after participation changes; closed activities keep navigation with participation controls disabled.
- Split long ship details and notes into pages, retaining their information within Discord's limits. Back returns to the filtered ship list.
- Corrected crafting material estimates for recipes that produce several items per craft, and mining trip estimates for fractional cargo amounts.
- Protected replacement and kept results from older cleanup timers, and refreshed interaction handling during continued browsing.
- Added visible Wiki API credit and source links to ship lists. Disabled server-only controls in direct messages.

## 3.4.0 - October 8, 2026

- Added UEX player sellers to weapon, material, and recipe-ingredient browsing. Player listings and NPC shop prices are shown separately.
- Added seller/buyer filters for price, quality, location, currency, and unit. Listings open on UEX so you can contact the trader there.
- Made searches and topic changes reuse the current menu instead of filling the channel with replies.
- Added **Close**, **Keep result**, and automatic cleanup for temporary menus. Shared hubs and crew boards stay in place.
- Made search, settings, and crew cards more consistent, and fixed Back navigation in ship and marketplace results.
- Added **Home → What’s new** for patch notes.

## 3.3.0 - October 8, 2026

- Added `/item`, `/blueprint`, and `/menu` as browsing entry points, while keeping the existing shortcuts.
- Connected Trade, Mining, Ships, and Crafting through activity menus, related-result selectors, and Back buttons.
- Added ingredient browsing so you can move from a recipe into materials, mining guidance, shops, and sources.
- Added Wiki article/search links, original Wiki data links, UEX price references, and public RSI source links.
- Split long recipes and results into pages. Improved exact matching and made ambiguous results clearer.
- Kept Wikelo barter separate from blueprint crafting, and preserved private/public preferences and server permissions.

## 3.2.0 - October 8, 2026

- Added first-run setup and personal/server defaults for language, pledge currency, ship budget, and private/public replies.
- Added highlighted activity sections, button-driven searches, and ship browsing by role and budget.
- Added `/settings`, `/config setup`, and reusable `/config panel` channel hubs.
- Added saved controls for SCC's own status and activity. I manage these because they affect SCC across every server.
- Used actual provider prices for the selected pledge currency, with labelled fallbacks when a source lacks that currency. In-game prices remain in aUEC.
- Improved optional account-linking explanations and protected personal public menus from other people changing them.
- Added translated navigation, setup, reply choices, and command descriptions across ten supported languages.

## 3.1.0 - October 8, 2026

- Added optional display of verified RSI handles and the last verification date on crew boards. Members control this separately for each server.
- Added weekly activities with local-timezone scheduling and fresh signups, jobs, and earnings records for each session.
- Added private activity reminders, delivery status, and cancellation when a member leaves or an activity closes.
- Added tracking and retries for crew-board updates, including changes to identity-display permissions.
- Added translations for the new command descriptions and preserved existing community records during the update.

## 3.0.2 - October 8, 2026

- Added encrypted recovery backups, off-device copies, and restoration checks.
- Added readiness checks for Discord, the database, and scheduled tasks, with separate warnings for provider outages and backup freshness.
- Replaced the older updater with a checked update-and-recovery process.
- Kept reports local for my review. Added editable, redacted previews before I choose to forward a report to a private repository.
- Improved credential redaction in support bundles and report exports, including Citizen iD client identifiers.
- Updated maintenance, security, backup, and recovery guidance.

## 3.0.1 - October 7, 2026

- Updated StarCitizen-API support to its v2 authentication and paginated ship catalog, with cached lookups and bounded retries.
- Added optional Citizen iD sign-in, verified RSI account linking, unlinking, and private `/identity` controls.
- Kept production and staging identities separate; staging profiles do not grant live verification.
- Added optional Discord sign-in to my private maintenance dashboard.
- Improved sign-in validation, login throttling, and protection for account forms and sessions.

## 3.0.0 - September 30, 2026

- Added guided task menus and grouped related commands under Trade, Ships, Cargo, Crafting, and Inventory.
- Added server-scoped activities, crew roles, capacity checks, jobs, and persistent crew boards.
- Added activities from crafting plans, saved material requirements, shortage jobs, and review notices when source data changes.
- Added shared material reservations, adjustment history, verification dates, and release of unused reservations when an activity closes.
- Added refinery-job tracking and reminders, plus rescue and escort requests with responder and expiry controls.
- Added income/expense ledgers, equal or weighted crew splits, settlements, and manual paid markers for in-game earnings.
- Added server feature switches and private maintenance controls.
- Corrected trade supply/demand handling, stock allocation by quality, and payout rounding. Improved route selection responsiveness.
- Preserved existing community records during the database update and kept records isolated between servers.

## 2.4.1 - September 29, 2026

- Added mining-resource, laser, modifier, loadout, sale, and trip-planning tools.
- Added refinery-method rankings, station yield bonuses, and capacity guidance.
- Added mission search, qualification paths, and mining-mission workflows.
- Added salvage-ship, sale, and cargo-trip planning.
- Added cached public citizen, organisation, and starmap lookups through StarCitizen-API, plus ship/starmap fallback data.
- Connected crafting ingredients to mining methods, locations, and sale information.
- Made autocomplete suggestions fit the selected operation, including shops, terminals, mining ships, inventory, alerts, and notes.
- Expanded `/start` and `/help`, and moved several raw data commands into more useful activity tools.
- Restricted shared source refreshes to me and improved handling of expected permission errors.
- Added command validation during the build so an invalid update can be rejected before deployment. Corrected the package-import issue from the superseded 2.4.0 package.

### Earlier changes included in the September 29 update

Versions 2.1.0 through 2.3.2 were installed together with 2.4.1. Separate release dates weren't recorded for these entries.

#### 2.3.2

- Fixed MOLE Teach's Special matching to use the standard MOLE family rather than the retired Carbon edition.
- Moved Teach's Ship Shop prices to the dealer-special edition, keeping them separate from the standard ship.
- Added an origin fallback for special editions without a current UEX price.
- Separated mining-ship cargo space from ore capacity and corrected reversed crew bounds.
- Added exact cargo-box limits from Wiki records and a catalog fallback during an upstream version failure.
- Fixed overlong translated cargo-command descriptions blocking command synchronisation.

#### 2.3.1

- Combined UEX and Wiki ship catalogs into one identity index, including Wiki-only and Teach's Special variants.
- Routed dealer-modified purchase and rental records to the correct editions and repaired missing ship identifiers through exact matches.
- Fixed ship descriptions that displayed raw data instead of readable text.
- Kept exact autocomplete selections from being matched again to another model.
- Added supported container sizes, cargo-fit guidance, and current/historical labels for purchase and rental records.
- Added cached Wiki vehicle data with a UEX fallback.

#### 2.3.0

- Added ship variant, edition origin, purchase, rental, and pledge information.
- Added Teach's Special configuration and Levski/Nyx source information.
- Added ship variants, comparison, and shop tools.
- Added rental-price caching, data freshness labels, and CStone/Wiki verification links.

#### 2.2.3

- Made exact ship autocomplete selections return the selected model and improved partial-name searches.
- Added published blueprint unlock-mission qualifications, including faction, standing, prerequisite contracts, legality, and release status.
- Added source links and game-data version labels to blueprint results.

#### 2.2.2

- Fixed valid blueprint unlock missions displaying as “Unknown.”
- Improved grouped mission results, duplicate counts, reward scope, and fallback information.
- Made it clear when an unlock is required but the current data does not publish its mission source.

#### 2.2.1

- Corrected Wiki blueprint pagination, deduplicated results, and refreshed the blueprint cache.
- Added support for the source's updated output-name and material-quantity fields.

#### 2.2.0

- Added `/start` and categorised `/help` guides for trade, crafting, ships, community tools, and server administration.
- Expanded language support to Russian, Korean, Simplified Chinese, and Traditional Chinese.
- Added translated command and option descriptions, with English fallback.
- Added autocomplete for commodities, terminals, ships, items, locations, blueprints, materials, inventory records, notes, alerts, and settings.
- Made empty autocomplete fields show useful examples and updated SCC's activity to point people to `/start`.

#### 2.1.0

- Added community notes with categories, tags, patch/version labels, references, search, editing, deletion, and member verification.
- Added personal/server language preferences, Discord-language detection, and the first six language catalogs.
- Added usage totals and server opt-out. Command analytics exclude user IDs, command arguments, and message content.
- Added official RSI service-status lookups and change notifications.
- Added private maintenance views for notes, analytics, and status subscriptions, and improved update/support validation.

## 2.0.0 - Release date not recorded

- Rebuilt SCC around shared services for Discord and private maintenance tools.
- Added health checks, logs, backups, inventory, a crafting planner, and alerts.
- Added Wiki blueprint data and the UEX API 2.0 integration.
- Replaced blocking network calls with asynchronous requests, timeouts, retries, and concurrency limits.
- Consolidated background refreshes into a managed scheduler with refresh locking.
- Isolated community records, inventory, preferences, blueprint ownership, and alerts between servers.
- Improved private-file exclusions, container permissions, log rotation, database reliability, and update/migration tools.
- Removed unsafe live reload behaviour and added controlled import of older records.

Use the [current command reference](COMMANDS.md) for today's commands and options. Read the latest patch notes in Discord under **Home → What’s new**.
