---
title: "Production Scheduling"
collection: projects
type: "Manufacturing"
permalink: /projects/production-scheduling/
role: "Optimization developer"
date: 2026-12-19
featured: 4
excerpt: "I developed production scheduling systems for manufacturing plants. On a benchmark of 3,000 synthetic orders, I cut runtime by 61.7% while preserving the optimal objective value."
---

I worked on scheduling systems deployed across multiple manufacturing plants. I translated production rules into constraints for order selection, material availability, machine capacity and operation sequences. I also adapted the models to each plant’s production process.

## Reducing scheduling time

I reworked the CP-SAT model so it considered only feasible production dates for each order. I moved calculations that depend solely on order and calendar data out of the solver. This reduced the number of constraints from 24,030 to 6,030 in a 30-day benchmark with 3,000 synthetic orders.

Both versions found the same optimal objective value. Using the same solver and hardware, the time to prepare the model, run scheduling checks and return one plan fell from **13.455 to 5.155 seconds**, a **61.7% reduction** for this workload.

## Revising a schedule

I also built an offline research prototype for flexible job-shop scheduling. It supports changes to orders and machine availability while keeping designated operations fixed. I implemented independent feasibility checks and a replay tool for tracking the effect of successive model revisions.

[Data science and optimization agents](/projects/project-4)
