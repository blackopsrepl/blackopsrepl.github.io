---
title: "SolverForge Workbench"
date: 2026-11-18
draft: false
description: "Deprecated, superseded by SolverForge Studio. A planning platform inside Hermes Agent: stock models for rosters, schedules and routes, models Hermes builds, and one workflow to solve, explain, replan and compare"
tags: ["Python", "Rust", "AI Agents", "Optimization", "SolverForge"]
---

<div class="lead"><p>A planning platform inside Hermes Agent. Pick a model, load a dataset, tune the rules, solve, and read why the plan came out the way it did, in the chat or on the plugin's own page in Hermes Desktop.</p></div>

> **Deprecated.** SolverForge Workbench is superseded by SolverForge Studio, a desktop app for planning problems that carries its four models forward. The plugin's repository is archived read-only and no longer maintained.

Shift rosters, factory schedules and delivery or service routes are all planning problems, each with dozens of rules that pull against each other. SolverForge Workbench gives Hermes one workflow for all of them, on your own machine. It ships four SolverForge models with every one of their constraints: employee scheduling (127), task scheduling (17), pick-up and delivery routing (36) and field service routing (64). When none of them fits the work, Hermes builds a new model with solverforge-cli, and it joins the platform with the same tools and pages.

<div class="keyword-list"><span class="keyword-pill"><img class="inline-icon" src="/icons/code.svg" alt="" width="16" height="16">SolverForge engine</span>
<span class="keyword-pill"><img class="inline-icon" src="/icons/list.svg" alt="" width="16" height="16">244 constraints</span>
<span class="keyword-pill"><img class="inline-icon" src="/icons/list.svg" alt="" width="16" height="16">37 Hermes tools</span>
<span class="keyword-pill"><img class="inline-icon" src="/icons/location-dot.svg" alt="" width="16" height="16">OpenStreetMap roads</span>
<span class="keyword-pill"><img class="inline-icon" src="/icons/download.svg" alt="" width="16" height="16">Checksum-pinned engine</span></div>

## A tour of the platform

<video controls preload="metadata" playsinline poster="cover.png" aria-label="A tour of SolverForge Workbench: the models page, a full workflow on the Turin field service demo, a hospital roster changed from the chat, and a model Hermes built itself."><source src="demo.mp4" type="video/mp4" /></video>

The tour opens on the models page, then runs the whole workflow on one of the demos: two days of building services in Turin, 30 technicians and 223 visits. After a minute every hard rule holds. A technician calls in sick, and the replan keeps 180 visits where they were and moves 59. A profile that weighs travel time higher saves four hours of driving but leaves more visits open, so the standard profile still ranks first. Then a ward manager moves a nurse's shift from the chat, and a model Hermes built itself opens in the same workbench.

## From data to a plan you can explain

<div class="timeline"><article class="timeline-item">
  <div class="timeline-item-icon"><img class="inline-icon" src="/icons/edit.svg" alt="" width="16" height="16"></div>
  <div class="timeline-item-card">
    <header><h3>Data you can edit</h3><span class="timeline-badge">Datasets</span><p class="timeline-subheader">One large demo per model, as an ordinary dataset</p></header>
    <div class="timeline-item-body"><p>A hospital month, a factory week, two days of Milan patient transport and two days of Turin building services. Every table opens in a grid with a typed editor for each field the model reads, working hours and lunch breaks included.</p></div>
  </div>
</article>


<article class="timeline-item">
  <div class="timeline-item-icon"><img class="inline-icon" src="/icons/code.svg" alt="" width="16" height="16"></div>
  <div class="timeline-item-card">
    <header><h3>Every rule by name</h3><span class="timeline-badge">Explain</span><p class="timeline-subheader">Hard, medium and soft</p></header>
    <div class="timeline-item-body"><p>A run gives a verdict in words, the score per level and the model's own measures. Every constraint lists what it cost and the matches it blames, and fill ranks the places a leftover item could still go.</p></div>
  </div>
</article>


<article class="timeline-item">
  <div class="timeline-item-icon"><img class="inline-icon" src="/icons/fork.svg" alt="" width="16" height="16"></div>
  <div class="timeline-item-card">
    <header><h3>Replan, not restart</h3><span class="timeline-badge">Changes</span><p class="timeline-subheader">A technician off sick, a new visit, a moved window</p></header>
    <div class="timeline-item-body"><p>A replan starts from the current plan and keeps what can stay. Each change makes a new dataset that remembers its parent, so earlier runs keep the data they were solved on.</p></div>
  </div>
</article>


<article class="timeline-item">
  <div class="timeline-item-icon"><img class="inline-icon" src="/icons/scale-balanced.svg" alt="" width="16" height="16"></div>
  <div class="timeline-item-card">
    <header><h3>Profiles and experiments</h3><span class="timeline-badge">Compare</span><p class="timeline-subheader">Weights and solve settings, side by side</p></header>
    <div class="timeline-item-body"><p>Save constraint weights and solve settings as profiles, run them against each other over the same datasets, and follow every solve over time.</p></div>
  </div>
</article></div>

## Screenshots

<div class="gallery"><img src="models.png" loading="lazy" decoding="async" alt="The models page: the four stock models and Crew Tasks, a model Hermes built, each with its rule counts and latest plan" />
<img src="roster.png" loading="lazy" decoding="async" alt="Employee scheduling: a hospital month's roster, one row per employee, beside the constraints with what each costs" />
<img src="factory.png" loading="lazy" decoding="async" alt="Task scheduling: a factory week, one lane per resource, beside the constraints with what each costs" />
<img src="routes.png" loading="lazy" decoding="async" alt="Field service routing: the Turin routes on a map along the roads, beside each technician's day" />
<img src="experiment.png" loading="lazy" decoding="async" alt="An experiment ranking the Standard and Short drives profiles on the same dataset, with their measures side by side" />
<img src="custom.png" loading="lazy" decoding="async" alt="A run of Crew Tasks, a model Hermes built with solverforge-cli: every hard rule kept and the assignments by worker" /></div>

## Links

<div class="github-card"><a href="https://github.com/blackopsrepl/hermes-solverforge-workbench">blackopsrepl/hermes-solverforge-workbench</a></div>

<a class="button" href="https://github.com/blackopsrepl/hermes-solverforge-workbench" target="_blank"><img class="inline-icon" src="/icons/github.svg" alt="" width="16" height="16" /> Source and setup</a>
<a class="button" href="https://solverforge.org/use-cases/hermes-workbench/" target="_blank"><img class="inline-icon" src="/icons/globe.svg" alt="" width="16" height="16" /> On solverforge.org</a>
