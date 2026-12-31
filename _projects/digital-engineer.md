---
title: "Digital Engineer"
collection: projects
type: "Industrial AI"
permalink: /projects/digital-engineer/
role: "Prototype designer and developer"
date: 2026-12-30
excerpt: "I built an offline prototype that lets engineers fit a process model, use it to schedule production and replay the plan under different operating conditions."
---

I designed and built an **offline prototype** for engineers who need to study a production plan before making changes on a plant floor. It connects three tasks that often sit in separate tools.

## From a process model to a production plan

I built a modelling tool that fits a process model to historical readings and exports it with its units and assumptions. The scheduling tool uses that model and operating limits to propose a plan. The simulation tool then shows how a shift in demand or a loss of equipment affects output and which limits the plan would violate.

I packaged each tool separately so engineers can use any one of them or pass a model and schedule between all three. The trial packages use synthetic cases and have no live plant connection.
