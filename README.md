# Blackjack Simulator

Practise blackjack basic strategy and card counting, track a bankroll and test betting systems with fast simulation. One HTML file, no build step, no dependencies.

![Blackjack Simulator settings: speed, betting style, payout and bet size.](preview.jpg)

## Play

**[▶ Play in your browser](https://cubicobelus.github.io/blackjack-simulator/blackjack_sim.html)**: nothing to download or install.

To run it offline, download `blackjack_sim.html` (open the file on GitHub and click "Download raw file", or use Code > Download ZIP) and open it in any modern browser. It is one self-contained file and needs no internet connection.

## Features

- Manual, Auto (adjustable speed), and Fast simulation modes
- Machine and real shoe gameplay
- Running Hi-Lo count, plus true count in Table mode
- Multiple betting systems
  - Martingale
  - Flat Betting
  - Custom Bet
- Selectable blackjack payouts
  - 3:2
  - 6:5
  - 2:1
- Bankroll tracking and profit graph
- Basic strategy trainer with feedback
- Keyboard shortcuts
- Insurance and pair splitting (table mode)

## Game Info

- 6-deck shoe; the dealer stands on all 17s
- The dealer checks for blackjack when showing a ten or an Ace
- Machine mode reshuffles before every hand; Table mode keeps one shoe and reshuffles at about 75% penetration
- Insurance pays 2:1 and, like splitting, is available in Table mode only
- Pairs can be re-split up to 4 hands, and doubling after a split is allowed; split Aces get one card each and can't be re-split
- Auto and Fast modes always play basic strategy; Manual mode tells you whether each decision matched it

## License

MIT, see LICENSE.
