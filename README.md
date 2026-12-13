# Multi-Rover Guidance and Navigation using Collaborative Deep Q Networks

A team of small rovers has to cover ground, avoid obstacles, and not collide with each other. Nobody is steering them. This project trains them to do it together with reinforcement learning.

## What I built

Each rover is controlled by a Deep Q Network. The rovers share what they learn, so one rover's experience improves the whole team instead of each rover starting from zero.

Two mission setups are included:

- **Scenario 1** — one shared network, three rovers
- **Scenario 2** — two networks, two rovers, with a cluster-level network coordinating the pair

Plots in each scenario folder show scores and collisions over training.

## Contents

- `Mission Scenario 1 - 1 Network 3 Rovers/` — code, map, plots
- `Mission Scenario 2 - 2 Networks 2 Rovers/` — code, map, trained networks, plots
- `Report - Multi-Rover Guidance and Navigation using Collaborative Deep Q Networks - Rohaan Ahmed.pdf` — full write-up

## Running it

The simulation uses Kivy for the map display. Run `rohaan_map.py` inside a scenario folder.

## Background

Graduate research work at the University of Toronto on autonomous multi-agent systems for planetary exploration.

Demo video stays in the original repository: https://github.com/rohaan-ahmed/Master-Repository
