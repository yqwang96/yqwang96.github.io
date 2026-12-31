---
title: "Gas Anomaly Detection for Mining Operations"
collection: projects
type: "Industrial analytics"
permalink: /projects/project-6
role: "Data scientist and developer"
date: 2025-02-01
excerpt: "I developed a multichannel sensor model and deployed an online warning service for mine gas anomalies. I also built tools for reviewing alerts against historical sensor patterns."
---

I worked on an early warning system for underground mines. I built the anomaly detection model, developed the interfaces for reviewing sensor data and helped deploy the service for more than 30 priority working faces.

## Detection and review

I combined readings from two sensor channels over 72-hour windows. I used recurrence plots to represent repeated patterns and continuous wavelet transforms to capture changes in frequency over time. I trained a model to combine these two views and tested how each contributed to anomaly detection.

I also worked on weak supervision for uncertain labels. I used dynamic time warping to retrieve historical sensor traces with similar patterns and developed visualizations for six types of anomalies.

## Deployment

I connected the model to live sensor data in ClickHouse and packaged the prediction API with Flask and Docker. I developed the visualization endpoints, prepared deployment documentation and helped troubleshoot integration with the monitoring system.
