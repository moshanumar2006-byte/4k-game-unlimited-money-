# Desi Game Club

A lightweight, mobile-first browser game prototype with four games:

1. Carrom
2. Ludo
3. Bubble Shooter
4. Sheep Fight

## Current status

- The initial HTML prototype is committed as `index.html`.
- The interface is responsive and intended for mobile browsers.
- This is an early prototype, not a finished or release-tested game.
- No Android APK/AAB has been built.
- No online multiplayer, accounts, AdMob integration, payments, or cash-redeemable wallet is connected.

## Gameplay limitations to fix

- **Carrom:** physics-based prototype now has striker drag-to-aim, coin collisions, friction, wall rebounds, pockets, score tracking, and alternating AI shots. It still needs browser playtesting, proper Carrom rules/foul handling, and AI shot-quality improvements.
- **Ludo:** playable rules prototype now includes four seats (you + three AI), dice rolls, token entry on 6, movement, captures, safe squares, home stretch, extra turns, and win detection. Browser playtesting and rule-edge-case review remain.
- **Bubble Shooter:** aiming and projectile movement, wall rebounds, hex-style neighbor matching, connected groups of 3+, floating-cluster drops, score, levels, and a descending-row pressure mechanic are implemented in the prototype. Browser playtesting and difficulty tuning remain.
- **Sheep Fight:** three selectable lanes, player sheep spawning, AI lane attacks, opposing-unit combat with health, base damage, energy regeneration, score coins, difficulty-based AI spawn pacing, and win/loss detection are implemented. Browser playtesting and combat balancing remain.

## Development priorities

1. Browser-test Ludo turn flow, captures, safe squares, and finishing rules.
2. Playtest and balance all four games, especially Carrom rules, Bubble Shooter matching/levels, and Sheep Fight combat pacing.
3. Add restart, win/loss, difficulty, and touch-control testing across all games.
4. Package an Android APK/AAB only after the browser version is stable.

## Scope

Only these four games are in scope. Initial gameplay is against AI/offline; online human multiplayer is not part of the current build.

Do not promise cash rewards for viewing or clicking ads. Monetization must be designed and checked against the relevant platform policies before implementation.
