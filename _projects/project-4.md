---
title: "Data Science and Optimization Agents"
collection: projects
type: "Data science and optimization"
permalink: /projects/project-4
role: "Platform developer"
date: 2025-06-01
featured: 3
short_title: "Data Science & Optimization Agents"
excerpt: "I built a data science assistant for a **team of over 100 people**. Colleagues can ask a question about a dataset and get a chart, a report and the code behind it."
---

I built a data science assistant for a **team of more than 100 people**. A colleague can upload a spreadsheet or select a database, ask a question in everyday language and receive a chart or report along with the analysis code.

## Making analysis reusable

I designed the workflow for turning a question into a query, running calculations and returning the results. Users can inspect intermediate tables, change a filter and continue the analysis without starting over. I added controls for approving sensitive actions and resuming interrupted tasks.

For planning problems, I connected the assistant to optimization solvers. Users can review the proposed objective and constraints, inspect the resulting plan and revise their requirements.

## Open-source research

I built [OpenOR-Synth](https://github.com/yqwang96/openor-synth) to generate optimization problems with checked solutions. It keeps variants of the same problem together so researchers can separate training and evaluation data.

I developed [OR-Agent-R1](https://github.com/yqwang96/OR-Agent-R1) to train language models to formulate a problem, call a solver and correct mistakes using its feedback.

[Enterprise reporting and network planning](/projects/enterprise-analytics/)
