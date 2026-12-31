---
title: "HeatCity · 热力之城"
collection: projects
type: "Heating simulation"
permalink: /projects/heatcity/
role: "Designer and developer"
date: 2026-12-31
personal: true
image: /images/heatcity.webp
image_alt: "A heat station and its controls in the snow-covered city of HeatCity"
excerpt: "I built a 3D district heating game and an offline simulator that share a thermal model of stations, pipes, radiators and homes."
---

HeatCity is a desktop simulation game I developed for macOS. Players operate a city heating network, manage heat supply and pump settings, and monitor comfort in individual homes.

<figure class="project-feature-figure">
  <img src="{{ page.image }}" alt="{{ page.image_alt }}" width="1440" height="900">
  <figcaption>HeatCity on macOS · Station controls and neighbourhood view.</figcaption>
</figure>

## My work

- Built the 3D city, station controls, household views and scenario editor.
- Modelled heat exchange, pipe transport, water flow, radiator output and heat storage in buildings. The editor exposes 26 parameters across six groups.
- Developed a programmable environment for testing forecasting and control algorithms with the same simulation engine as the game.
- Added saved scenarios, replay and reporting for temperature, energy consumption, operating costs and comfort.

The game and experiments run offline with synthetic cities. I keep this simulation work separate from my [deployed heating platform](/projects/project-5).
