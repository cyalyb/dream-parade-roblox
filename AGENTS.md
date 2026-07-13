# Dream Parade — Agent Instructions

You are working on a Roblox Luau project called Dream Parade.

Dream Parade is a social cooperative Roblox game where players complete short expeditions, collect Sparks, customize moving parade platforms, collect companions, and join server-wide parades.

Core design rules:

- Monetization must be fair.
- No pay-to-win.
- No gambling.
- No paid random loot boxes.
- No fake discounts.
- No manipulative pressure mechanics.
- Robux products should be cosmetic, social, convenience-based, or support-based.

Technical rules:

1. Use Luau.
2. Use `--!strict` when practical.
3. Client never controls economy.
4. Server validates every reward, purchase, item equip, expedition completion, and currency change.
5. Do not trust RemoteEvent arguments.
6. Validate types, ranges, IDs, ownership, cooldowns, and rate limits.
7. Use DataStoreService with `pcall`.
8. Use `UpdateAsync` for persistent profile writes.
9. Do not yield inside `UpdateAsync` callbacks.
10. Developer Products must be granted only through `MarketplaceService.ProcessReceipt`.
11. Game Pass ownership must be checked server-side.
12. Use placeholder product IDs and pass IDs with clear TODO comments.
13. Keep modules small and focused.
14. Do not rewrite unrelated files.
15. After each change, explain modified files and manual Roblox Studio test steps.

Project structure:

- `src/ReplicatedStorage/Shared/`
- `src/ServerScriptService/Services/`
- `src/StarterPlayer/StarterPlayerScripts/`

MVP target:

- one hub;
- one expedition;
- one moving parade route;
- one platform template;
- basic player profile;
- Sparks currency;
- daily reward;
- item catalog;
- safe RemoteEvents;
- basic cosmetic shop;
- basic parade rewards.