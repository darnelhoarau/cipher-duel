# Cipher Duel

A two-player online game for practising classical ciphers. Both players get the same message and race to encrypt or decrypt it.

**Play:** https://darnelhoarau.github.io/cipher-duel/

## How to play

1. Type your name and press **Create a room**. You get a 6-character room code.
2. Send the code (or the invite link) to your opponent. They type it under **Have a room code?** and press **Join**.
3. As the room creator, you pick the ciphers, the task (encrypt, decrypt or mixed), the number of rounds and the time per round.
4. Press **Start match**. The first correct answer earns a bonus. A wrong answer locks you out for 3 seconds.

You can also press **Practise solo** to play alone.

## Ciphers

Caesar, Atbash, keyword substitution, affine, Vigenère, Playfair, Hill (2×2), one-time pad, rail fence and columnar transposition.

House rules: A = 0 … Z = 25. Playfair puts I and J in the same cell and uses X as filler. Hill and columnar pad short messages with X.

## How it works

It's one HTML file with no backend. The two browsers connect directly using [PeerJS](https://peerjs.com/) (WebRTC). The room creator's browser runs the match and checks the answers. On some very strict networks (school or office Wi-Fi) the direct connection can fail. If that happens, try another network or mobile data.
