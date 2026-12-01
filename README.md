# Epic War Dynasty

A browser strategy game with a medieval pixel art style. Players build villages, train troops, explore caves, form alliances and attack each other on a shared map.

**Play it:** https://www.epicwardynasty.es

![Buildings in a village](screenshots/buildings.jpg)

The game is in Spanish for now.

## About this repository

This repository only shows the project. The game code is kept private so that players cannot study it to cheat.

## How it was made

I built Epic War Dynasty with the help of AI tools (Claude for the code, Gemini and Canva for some of the artwork). I decided what the game should do, tested every change in the game myself and made the final calls on rules and balance. I am still learning the technical side, and this project is how I am learning it.

I started it in April 2026, alongside my full time job as a repair technician.

## What the game has

- Villages with buildings, resources and upgrade queues
- Troops, a smithy and a battle simulator
- Caves to explore and creatures to fight
- Alliances with chat and private messages
- A shared map with attacks, spying and reinforcements
- A ranking and protection for players who lose a big battle
- Several visual themes

## What I have learnt so far

- How a game server keeps the rules on its side so the browser cannot be trusted with them
- Testing changes on a copy of the live database before applying them
- Running a small web server: backups, updates and basic security
- Looking for ways players could cheat, and closing them

## Built with

Plain HTML, CSS and JavaScript in the browser, and a self hosted PostgreSQL database (Supabase) on a rented server.

## Screenshots

| | |
|---|---|
| ![World map](screenshots/map.jpg) | ![Creatures](screenshots/creatures.jpg) |
| World map | Creatures |
| ![Battle simulator](screenshots/simulator.jpg) | |
| Battle simulator | |

## Contact

Jesús, County Meath, Ireland. You can find me on LinkedIn.

© 2026 Jesús. All rights reserved. The artwork and text in this repository may not be reused without permission.
