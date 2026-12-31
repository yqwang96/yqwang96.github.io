---
title: "Mapping Hourly Solar Radiation"
collection: projects
type: "Solar radiation modelling"
permalink: /projects/project-8
role: "Researcher"
date: 2026-10-06
excerpt: "I reconstructed hourly solar radiation on a grid **four times finer in each direction** and measured how well the model captured differences between nearby locations."
---

I developed a model that maps hourly surface solar radiation from a **0.25° grid to a 0.0625° grid**. Each original cell becomes 16 smaller cells. The aim is to tell whether neighbouring locations receive different amounts of sunlight, an important distinction in solar resource assessment.

## What improved at the finer scale

I separated errors in the average radiation over an area from errors in the differences between locations within it. The model reduced the mean squared error in those local differences by **4.17%** compared with a similar-sized baseline. That improvement held in all 12 months of the 2024 validation data.

The comparison used the CLDAS reference weather product. Assessing accuracy at individual solar sites would require independent measurements on the ground.
