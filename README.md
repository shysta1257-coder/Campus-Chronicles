# Fintech Simulation Game

A browser-based, narrative-driven fintech game designed to make financial literacy interactive and practical for students.

---

# Overview

This project is a gamified simulation where players navigate an interactive world and make real-world financial decisions such as budgeting, saving, and investing.
Instead of learning finance theoretically, the game focuses on **learning by doing** through scenarios and outcomes.

---

# Features

* Open-world style navigation with camera follow
* Isometric environment (buildings, trees) rendered on Canvas
* Narrative engine with 19 story beats across 8 semesters
* HUD system (stats, quest log, dialogs, notifications)
* Decision-based progression system

---

# Tech Stack

* HTML5 Canvas (2D):
  Entire game world rendered per frame using `canvas.getContext('2d')`

* Vanilla JavaScript:

  * Game loop using `requestAnimationFrame`
  * Player movement & basic physics
  * Camera system & depth sorting
  * NPC detection & interaction
  * Narrative/story progression engine

* CSS3:
  UI layers including HUD, modals, event dialogs, narration banners, and toast notifications using `position: fixed`

---

# How It Works

The game runs on a custom-built rendering loop where all objects (player, environment) are drawn every frame.
Player decisions trigger narrative events, which influence progression through multiple stages representing different phases of student life.

---

# Purpose

To bridge the gap between theoretical financial knowledge and real-world application by providing a safe, interactive environment for experimentation.

---

# Current Status

Functional prototype with core gameplay mechanics and narrative system implemented.

---

# Future Improvements

* Save/load game state
* More complex financial systems (loans, taxes, market simulation)
* Expanded storyline & branching decisions
* Sound design and animations
* Mobile responsiveness

