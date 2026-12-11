# Full Court — AI Agent Instructions

## Mission
Build a polished, satisfying basketball-card collecting game. Prioritize a coherent game experience over isolated cosmetic tweaks.

## Non-negotiable project rules
- Work only on `redesign/game-ui`. Never commit to or merge into `main` unless the owner explicitly asks.
- Preserve the existing `fullcourt-save` localStorage key and migrate old save data safely. Never wipe a player's collection or currency as a shortcut.
- Use real NBA player headshots from the existing NBA CDN IDs in the player data. Do not substitute AI-generated fake player portraits.
- Create original card layouts and pack artwork. Do not copy Topps/Panini branding or reproduce their exact card templates.
- Keep the game usable on desktop and mobile, with keyboard/tap alternatives for drag interactions.
- Respect `prefers-reduced-motion`.
- Avoid adding paid services, API keys, or build dependencies unless they are genuinely necessary and approved.

## Game direction
- The pack should feel physical: sealed foil wrapper, visible tear/opening, then a face-down stack of five cards.
- The top card should be draggable/slidable upward to reveal its front. The next card should visibly move into position. Keep a tap/button fallback.
- Revealed cards should have distinctive, legible fronts: real player photo, name, team, position, rating, rarity, and premium finish.
- Rarity should be readable and visually distinct without making common cards look broken or unfinished.
- Give collecting a clear loop: open packs with earned coins, discover players/rarities, build a collection, complete goals, and earn in-game rewards.
- Random pulls are in-game only; do not add real-money purchases, cash-out, betting, or external payment flows.

## Engineering workflow
1. Read the current implementation before editing. Preserve working features and existing save fields.
2. Make cohesive, multi-part improvements rather than claiming a redesign after a few CSS changes.
3. Validate JavaScript syntax, unique HTML IDs, and all referenced element IDs after edits.
4. Test the full pack flow: select pack → open wrapper → show stack → reveal five cards one at a time → finish → confirm cards and coins persist after refresh.
5. Test desktop and narrow/mobile layouts, including pointer drag and tap fallback.
6. If browser testing is unavailable, state that clearly. Never claim a live browser test was performed when it was not.
7. Keep commits focused and descriptive. Fetch the branch again after every write to verify the published content.

## Current implementation notes
- The game is a mostly self-contained `index.html` app.
- Main navigation views: Home, Open Packs, My Collection, Quick Sell, Challenges.
- Pack types: Rookie, All-Star, Legends.
- Five cards per pack.
- Save key: `fullcourt-save`.
- Current branch: `redesign/game-ui`.
