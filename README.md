# Bombay Mahjong – Game Picker

A one-page random picker for the **Bombay Mahjong booklet**. Answer two questions, tap **Spin the tiles**, and it gives you the exact hand to play, its pattern, its limit, the booklet page and the section tab colour.

Everything is in one file, `index.html`. It has no sign-in, no app to download and no database.

## How to use it

1. **Which games?** Choose *Variations only* or *Include wind rounds*.
2. **How long?** Choose *Short (warm-up)*, *Long* or *Either*.
3. Tap **Spin the tiles**. Three tiles shuffle, then land on the section, the hand and the page.
4. Don't like it? Tap **↻ Spin again**.

For **South Small Cards**, every player plays their own card. So the picker deals 4 different cards straight away, one each for East, South, West and North, with page and limit. Tap **↻ Re-deal the cards** for a new set.

The page opens with *Include wind rounds* and *Either* selected.

## Secret chits (Seeta Aur Geeta and Bluff Master)

These two games need paper chits. Instead, use `seeta-chits.html` or `bluff-chits.html`. When the picker lands on either game, it shows a **Draw the secret chits →** button.

- Pass one phone around the table. **East** (the Dominant Wind) picks first, then South, West and North.
- Tap a face-down tile to see your chit full-screen, then tap **Hide & pass the phone**.
- Each chit is seen **once only**. Its tile is then locked and shows "Taken by East" (or whichever seat took it).
- **Seeta Aur Geeta:** 2 × G (Geeta, odd) and 2 × S (Seeta, even).
- **Bluff Master:** Red, White, Green and Wind gangs.
- There's no reset button. **Refresh the page** to draw new chits. A refresh in the middle of a draw also starts over, and everyone must redraw.

## How the picking works

- It picks in two steps: first a **game**, using its weight, then **one hand inside that game**, at random.
- So a game with many hands (Simon Says has 101) counts as **one game**, not 101. It doesn't swamp the rest.
- A **higher weight means more likely.** A game with weight 3 comes up 3 times as often as a game with weight 1. **0** turns a game off.
- **Simon Says ★ hands** (the booklet's most popular ones) are twice as likely within Simon Says. You can turn this off.
- **No repeats:** none of your last 5 picks will come up again. You can turn this off.

### Default weights

| Game | Weight |
|---|---|
| West: Goulash | 3 |
| Mahjong Gita | 2.5 |
| Simon Says | 2 |
| South Small Cards | 1.5 |
| North: East's Choice | 1.5 |
| Everything else | 1 |

### Changing weights (for players)

Open **Chances & weights** under the Spin button. Change any number, and the **Chance now** column updates straight away. **Reset to default weights** puts the numbers above back.

Changes save **only on that phone or browser**. They don't change the defaults for anyone else. Private/incognito mode and clearing browser data lose them. The two answers, the ticks and **Recent picks** are saved the same way.

## What's in each group

**Wind rounds** (added by *Include wind rounds*): East No Passport, East Passport, Passport by Card Size, South Small Cards, West Goulash and North (East's Choice).

**Variations:** Themed East Hands, Mahjong Gita, the Madam Mahjong games, Simon Says, Tamasha 1–3, Tiffin Games 1–2, Agent Vinod, What Happens in Vegas…, Ten Kings, Jewel Thief, Yeh Jawaani Hai Deewani and Tic-Tac-Toe.

**Short (warm-up):** East No Passport, East Passport, Passport by Card Size, Themed East Hands, South Small Cards, Mahjong Cricket, Simon Says, Tamasha 1, 2 & 3 and Tiffin Games 1.

**Long:** everything else.

In total there are 29 games and 283 hands.

## Editing the file

Everything below is in the `<script>` section of `index.html`.

| To change | Look for | Example |
|---|---|---|
| Default weights | `DEFAULT_W` | `{south:1.5, west:3, north:1.5, gita:2.5, simon:2}`. Any game not listed is 1. |
| Short or long | the game's `len:` | `len:'short'` or `len:'long'` |
| Wind round or variation | the game's `kind:` | `kind:'wind'` or `kind:'var'` |
| A hand's wording, limit or page | the game's `hands:` list | `[number, 'Name', 'Pattern', 'Limit', 'page', star]` |
| Section names and tab colours | `SEC` | `east: {name:'East', colour:'Red', hex:'#C0392B'}` |

Each game's id (used in `DEFAULT_W`) is its `id:`, for example `south`, `west`, `north`, `gita`, `simon`, `tam1`, `tif2` or `cricket`.

The colours and fonts (Fraunces and Inter) match the booklet. If there's no internet, the page still works, but in plain fonts.

## Credits

The hands and rules are from the Bombay Mahjong booklet by Manali Kapadia. The Madam Mahjong games (Seeta aur Geeta, Friends and Family 2.0, Hum Aapke Hain Koun?, Rama Navami, Mahjong Cricket, Psycho Lover, Secret Syndicate, Siddhi & Buddhi and Bluff Master) are Madam Mahjong variations, from madammahjongindia.com. Other variations are adapted from games shared by the Mahjong community.
