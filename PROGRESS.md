# Mechanics Atlas — progress log

## 2026-12-12 (Phase 8: third wave planned, Roll & Move built)
- Accomplished: Added 22 new entries from a gap review (third wave in `mechanics.js`), each with hook, watchFor, examples and a `brief`. Built Roll & Move (16 steps, ~5 min) and wired it in. Atlas now 45 built, 21 coming soon, ~192 min.
- Planned: Betting on Outcomes, Chit-Pull Activation, Deck Construction, Mancala & Sowing, Polyomino Packing, Area Movement, Enclosure, Role Selection, Programmed Actions, Rondel, Shares & Stock Holding, Upkeep & Decay, Conveyor Market, Limited Communication, Semi-Cooperative Play, Clue Giving & Association, Time Track, Intransitive Balance, Solo Play & Automa, Campaign & Legacy, Real-Time Play.
- Decisions: Snail Sprint (20 spaces; dew at 4 and 11 = +3, mud at 8, 15, 18 = −3; rolls 6 6 5 5 1 5 6 1). Version A, one snail each: Bo wins with 0 decisions. Version B, same rolls, two snails each: Ada spends the 1 on the back snail to dodge the mud, then rolls 6 to finish; Ada wins. Bo moves one snail in both versions so only Ada's choices change. Ends with four ways designers add a decision to a roll.
- Checks: stepped all beats forward and back, and loaded the hub and player, with no script errors. The Playwright checker could not run in this session (no Chromium available), so the contact sheet still needs a look.
- Next: build the next third-wave entries (suggested order: Role Selection, Programmed Actions, Rondel, Betting on Outcomes, Limited Communication), then Phase 5 links.

## 2026-11-02 (Phase 4: all 44 mechanics built)
- Accomplished: Built Resource Conversion, Voting and Simultaneous Action Selection in the new style Wan asked for: several opening steps on the game's background and winning condition, then each decision shown with options and a "Think:" line. Atlas now 44 of 44 built, ~187 min. All pass the checker.
- Decisions: Carpenter's Yard (6 turns; chain Saw 2:1 → Craft 2:1 = 6 pts; Sell 2 wood → 1 pt): chain-then-shortcut scores 7 vs 5; a 1:1 market boom flips the best route (10 vs 8). Village council (5 members, first to 12 coins, 3 of 5 to pass): a self-serving bill fails, a shared bill passes, the leader cannot buy a vote, a coalition taxes the leaders, a secret ballot hides a broken promise. Harbour fishing (Reef 8 / Bay 5 / Shallows 2, shared grounds split): Ada wins 15–11–8 by predicting the others, with a payoff matrix for the last decision.
- Next: Phase 5 ("Pairs well with" links), Phase 6 (printable handouts), Phase 7 (final check). Consider giving older walkthroughs the same background/decision treatment.

## 2026-11-02 (rework: Tableau Building and Multi-Use Cards)
- Accomplished: Both animations now explain the game before it starts and show the reasoning behind each decision (15 steps each, ~6 min).
- Tableau Building: setup beat (hand of six, 6 turns, +2 acorns, acorns score nothing); turn 1 and turn 2 decision tables with payback math; rule of thumb (value = effect × turns left); new play order Shed → Lantern → Bridge → Lookout → Owl → Treehouse scores 10, compared with the old order (triggers late) at 7.
- Multi-Use Cards: setup beat (first to 10, draw 1 a turn, coins expire, rival at 4); "now / later / forever" framing of the three uses; a "Think:" line on every plan; three-turn projection with fixed draws (Well, Lighthouse, Well): A 5, B 6, C 8; early vs late game (invest vs cash in).
- Next: Wan to test; then consider the same check on other worked-example animations; Phase 4.

## 2026-11-02 (Phase 3: chance and space gaps)
- Accomplished: Built Event Decks, Hidden Movement and Modular Boards & Exploration. Atlas now 41 built, 3 planned, ~164 min. All pass the checker.
- Decisions: Event deck of 6 Calm (+1 repair) / 3 Gust (−1) / 3 Storm (−3), shelter 10: shuffles lose the village; a stacked deck ends at 3; an escalating stack (same cards, gusts moved later) ends at 2. Hidden movement on a 12-space grid, reveal every 3rd turn, caught on turn 4. Modular board scores corners by the sum of three tiles (Gold 3, Field/Forest 2, Hill 1, Desert 0).
- Next: Phase 4 (Resource Conversion, Voting, Simultaneous Action Selection).

## 2026-11-02 (Phase 2: Game Structure complete)
- Accomplished: Built Variable Player Powers, Game End Triggers and Scoring Systems. The Game Structure family is complete (6 of 6). Atlas now 38 built, 6 planned, ~152 min. All pass the checker.
- Decisions: Powers measured in turns to a first house (base 7; Merchant 4 was the outlier, fixed to 5 with a 2-wood trade limit). Game end: fixed 8 rounds (Bo wins on a planned last turn), first to 15 (Ada wins in round 5), supply of 30 (leader rushes it). Scoring: running (Ada 21), end bonuses (Bo 25), hidden goals (Cy 25).
- Next: Phase 3 (Event Decks, Hidden Movement, Modular Boards), Phase 4, then links, handouts and final check.

## 2026-11-02 (Phase 0 + 1: Game Structure family)
- Accomplished: Added a sixth family, Game Structure, and 12 new "Coming soon" entries with briefs (6 structure, plus Event Decks, Hidden Movement, Modular Boards, Resource Conversion, Voting, Simultaneous Action Selection). Built Feedback Loops, Input vs Output Randomness and Turn Order & Initiative. Atlas now 35 built, 9 planned. All pass the checker.
- Decisions: Feedback loop income = 1 + 1 per 3 points; catch-up rule = +2 for last place (gap 9 vs 0). Input/output uses the same rolls 2, 6, 3 (4 points vs 7). Turn order: fixed 15/9/3, rotating 9/9/9, last place first 11/9/7, bidding for first pick.
- Next: Phase 2 (Variable Player Powers, Game End Triggers, Scoring Systems).

## 2026-11-02 (final 3: all planned mechanics built)
- Accomplished: Built Dice Placement (Market / Tower / Forge / Low Road), Negotiation & Trading (four players, a win-win deal, the leader refused, a broken promise) and Take-That (race to 15, attacks on the leader, kingmaking, elimination). Atlas now 32 mechanics, 0 planned, ~132 min. All pass the checker.
- Decisions: Every planned brief is now built; the "Coming soon" path in index.html is kept for future additions. Invented characters are referred to by name, not pronouns.
- Next: classroom review of the 12 new animations; consider a "Game Structure" family.

## 2026-11-02 (3 more, batch 3)
- Accomplished: Built Pattern Building (5×5 garden, one tile finishes two goals), Pick-Up & Deliver (five towns, greedy vs chained routes) and Supply & Demand Markets (coal track 1–8, three buyers, refill). Atlas now 29 mechanics, 3 planned, ~120 min. All pass the checker.
- Decisions: Pattern goals: line of 3 (+3), 2×2 block (+4), four corners (+5). Deliver: greedy 7 coins vs chained 13 in the same 4 turns. Market: buyers pay 4 / 8 / 13 for the same 3 coal; refill fills down from the remaining supply.
- Next: Dice Placement, Negotiation & Trading, Take-That.

## 2026-11-02 (3 more, batch 2)
- Accomplished: Built Ladder Climbing (four-player climb with a bomb), Tableau Building (treehouse village, 6 turns and a trigger chain) and Grid Movement & Line of Sight (squares vs hexes, LOS, cover, bog terrain). Atlas now 26 mechanics, 6 planned, ~108 min. All pass the checker.
- Decisions: Ladder hands shown open for teaching; Bo wins with a bomb of 2s to show the lead matters more than high cards. Tableau economy: +2 acorns a turn, Seed Shed pays back 5 for 1. Grid: hit on 3+ open vs 5+ in cover; bog costs 3 so the 7 MP detour beats the 9 MP straight line.
- Next: Pattern Building, Pick-Up & Deliver, Supply & Demand are next in the planned list.

## 2026-11-02 (3 more)
- Accomplished: Built Dice Pools & Successes (ember dice tray), Bag Building (garden seed bag) and Multi-Use Cards (harbor town hand) from their briefs. Atlas now 23 mechanics, 9 planned, ~96 min. All pass the checker.
- Decisions: Invented content kept simple: hits on 5–6 with one reroll of misses (3 dice + reroll = 6 dice at 91%); bag of 7 Sprouts / 3 Blooms, +2 Blooms twice, then 2 Weeds; hand of Lighthouse / Ferry / Market / Well with three plans compared. Pushed straight to main at Wan's request (no branch/PR), so mechanics.js was updated directly.
- Next: build more planned items on request (Ladder Climbing, Tableau Building, Grid Movement next in order).

## 2026-11-01 (3 more)
- Accomplished: Built Roll & Write (lighthouse logbook), Action Points (dig site) and Deduction (who stole the cake) from their briefs. Atlas now 20 mechanics, 12 planned, ~84 min. All pass the checker, verified offline; tour now runs in family order.
- Decisions: Builders' invented rules kept (logbook scoring Tide +3 / Star +5 / Storm −2; dig costs 2→3 AP comparison).
- Next: push update to ProfChiu/MechanicsAtlas once Wan approves; build more planned items on request.

## 2026-11-01
- Accomplished: Became a standalone project (split from the GAME121 course repo, history kept). 17 mechanics built and verified offline; 15 more scaffolded as "Coming soon". Published publicly via GitHub Pages for class sharing.
- Decisions: Watch-and-learn only; fonts bundled for offline use; data in mechanics.js; ANIMATION_CONTRACT.md governs new animations.
- Next: build planned mechanics on request; consider a "Game Structure" family.
