# Worm chess

A chess game you play in the browser, on a phone or a computer.

- **Worm chess:** play a beginner bot while a giant wyrm crawls across the board eating pieces.
- **Normal chess:** six bots, from Pip (250) to Impossible (Stockfish 19), with an opening book, a color choice, resigning, and a full game review that marks every move.
- **Play with a friend:** in Normal chess, tap **Create a game link** and send it to a friend. You both play the same side against the bot and take turns: you, the bot, your friend, the bot. Your friend just opens the link, no account needed.

## How it works

Everything is in `index.html`. Two libraries load from jsDelivr when needed:

- [stockfish.js](https://github.com/nmrugg/stockfish.js) (GPL-3.0), the Stockfish chess engine compiled for the browser.
- [PeerJS](https://github.com/peers/peerjs) (MIT), which connects the two players' browsers through PeerJS's free public server.

The game you host runs on your device, including the bot; your friend's device sends its moves to yours.
