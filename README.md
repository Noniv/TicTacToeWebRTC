# TicTacToe WebRTC

Two-player Tic-Tac-Toe that runs between two browsers on different PCs, peer-to-peer over a WebRTC data channel. There is no game server: the players swap two codes by hand to connect.

## How to play

1. Both players open `index.html` (from disk or from a static host such as GitHub Pages).
2. **Player 1** clicks **Host a game** and sends the invite code to the other player.
3. **Player 2** clicks **Join a game**, pastes the invite, clicks **Create reply code** and sends the reply back.
4. **Player 1** pastes the reply and clicks **Connect**.

The host plays X and the guest plays O. Who goes first alternates each round.

## Notes

- The page uses Google's public STUN server (`stun.l.google.com`) only to find each browser's public address. Game moves go directly between the browsers.
- If both players are behind strict NATs (some corporate or mobile networks), a direct connection may fail. That case needs a TURN relay, which this project does not include.
