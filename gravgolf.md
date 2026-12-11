---
layout: page
title: GravGolf
permalink: /gravgolf/
description: A 2D physics-based puzzle game where you use gravity to guide your probe home.
---

<img class="banner" src="{{ '/docs/assets/GravGolf/gravgolf_title_banner.png' | relative_url }}" alt="GravGolf">

# GravGolf

**A 2D physics-based puzzle game where you use gravity to guide your probe home.**

GravGolf is mini-golf set in space. Instead of swinging a club, you launch probes into the void and
use the pull of planets to bend your path to the target. It has 26 levels and a built-in level editor.

<video src="{{ '/docs/assets/GravGolf/gravgolf_gameplay.mp4' | relative_url }}" autoplay loop muted playsinline width="100%"></video>

## What's new

* **Space theme:** a new look with an animated starfield menu, the Orbitron typeface, and a mission-style HUD that tracks your sector, launches and time.
* **Better level editor:** delete objects, tidier layout, and moving planets now follow their paths correctly in custom levels.
* **Godot 4.6:** updated to the latest engine release.

## Key features

* **Newtonian physics:** gravity isn't a suggestion. Slingshot around planets using Godot's 2D physics.
* **Lethal black holes:** touch an event horizon and your probe is gone.
* **Wormholes and repulsors:** jump across the map, or get pushed away from danger.
* **Moving planets and obstacles:** later levels make timing as important as aim.
* **Persistent trails:** earlier attempts stay on screen so you can learn from each miss.
* **Level editor:** build, test and save your own levels.

## How to play

1. **Aim:** click and drag anywhere to draw your launch vector.
2. **Launch:** release to fire the probe.
3. **Navigate:** watch gravity bend the path around planets and hazards.
4. **Iterate:** missed? Your trail stays. Adjust the angle or power and try again.

## Screenshots

<div class="shots">
  <figure><img src="{{ '/docs/assets/GravGolf/main_menu.png' | relative_url }}" alt="Main menu"><figcaption>The new space-themed main menu</figcaption></figure>
  <figure><img src="{{ '/docs/assets/GravGolf/aiming.png' | relative_url }}" alt="Aiming a launch"><figcaption>Drag to aim and set power</figcaption></figure>
  <figure><img src="{{ '/docs/assets/GravGolf/gameplay_trails.png' | relative_url }}" alt="Probe trails around two planets"><figcaption>Trails from earlier attempts</figcaption></figure>
  <figure><img src="{{ '/docs/assets/GravGolf/gameplay_wormhole.png' | relative_url }}" alt="Wormhole and repulsors"><figcaption>Wormholes and repulsors</figcaption></figure>
  <figure><img src="{{ '/docs/assets/GravGolf/level_complete.png' | relative_url }}" alt="Level complete"><figcaption>Level complete</figcaption></figure>
</div>

## Built with

[Godot Engine 4.6](https://godotengine.org/) and GDScript, with unit tests that check every level is solvable.
