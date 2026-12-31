# Void Runner — Infinity Edition

A cinematic space arcade game. Steer your ship through an asteroid field with
blasters firing, hunter drones and comets incoming, and a dreadnought boss
waiting in the dark. Grab glowing orbs and gems, chain near-miss combos into
FEVER mode, pick your ship skin, and collect shield, magnet, slow-mo and 2×
power-ups as the levels speed up.

Sign in with Google to save your best score and compete on the global
top-10 leaderboard.

**Play:** https://scratchinstructor1-glitch.github.io/Void-runner/

## How to play

- **Move:** drag, mouse, or WASD / arrow keys
- **Blasters:** fire by themselves — just aim by steering
- **Dash:** press the DASH button (or Space) to smash through danger
- **FEVER:** chain a ×12 combo to trigger FEVER mode
- **Boss:** beware the dreadnought every 3 levels
- Choose your ship (Nova, Viper, Solar, Venom) before you launch
- **Leaderboard:** sign in with Google and your best score joins the global
  top 10 (you can still play without signing in)

## About this site

The whole game is a single `index.html`. It loads fonts from Google Fonts
(with system-font fallbacks) and uses Firebase Authentication and Firestore
for Google sign-in and the global leaderboard. It's hosted free with GitHub
Pages from the `main` branch of this repository.

## Updating the game

Replace `index.html` with a new version of the game file and commit to `main`.
GitHub Pages republishes automatically within a few minutes.

## Coins, shop, badges & screen tilt

Earn coins from your score each run and spend them in the ship shop on new
skins. Unlock achievement badges for milestones like first flight, big
combos, boss kills and FEVER mode. Extra on-screen buttons and an optional
screen-tilt effect (the view tilts as you steer — steering stays on
drag/keys/buttons) round out the cockpit.
