# Carrom

A proper carrom board: flick, pot, and cover the queen.

**Play it: https://shineyrbl-byte.github.io/carrom-board/**

![Carrom](screenshot.png)

## How to play

Slide the striker, pull back anywhere on the board, and let go. Clear your nine coins. The queen needs one of your own coins with her or right after. Play the computer at two levels, or a friend on the same screen.

## How it works

`logic.js` has the physics and the rules. The computer tries out shots with the same physics and picks the best, then its hand shakes a little.

## Run it

Plain HTML, CSS and JavaScript, with no build step and no keys.

```
npm test
npm run dev   # http://localhost:4190
```
