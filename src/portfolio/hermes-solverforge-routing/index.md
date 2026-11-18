---
title: "SolverForge Routing"
date: 2026-11-06
draft: false
description: "A Hermes Agent plugin that orders your stops on real roads and repairs the trip when your plans change"
tags: ["Python", "Rust", "AI Agents", "Optimization", "SolverForge", "Hackathon"]
---

<div class="lead"><p>Tell Hermes where you need to go. A SolverForge constraint solver chooses the visiting order, and the road route opens beside your conversation.</p></div>

A list of stops is not a driving route. The fastest order depends on which streets connect, which way you can drive them, where you start, and where you need to finish. This plugin gives Hermes Agent a SolverForge solver and a local road graph built from OpenStreetMap: you supply the places, Hermes resolves them, the solver orders the visits, and the map shows the roads between them. The plugin is listed in the [Hermes Marketplace](https://hermes-agent.nousresearch.com/marketplace/solverforge-routing).

<div class="keyword-list"><span class="keyword-pill"><img class="inline-icon" src="/icons/code.svg" alt="" width="16" height="16">SolverForge engine</span>
<span class="keyword-pill"><img class="inline-icon" src="/icons/location-dot.svg" alt="" width="16" height="16">OpenStreetMap roads</span>
<span class="keyword-pill"><img class="inline-icon" src="/icons/list.svg" alt="" width="16" height="16">15 Hermes tools</span>
<span class="keyword-pill"><img class="inline-icon" src="/icons/phone.svg" alt="" width="16" height="16">Phone handoff</span>
<span class="keyword-pill"><img class="inline-icon" src="/icons/download.svg" alt="" width="16" height="16">Checksum-pinned engine</span></div>

## See it plan a day

<video controls preload="metadata" playsinline poster="cover.png" aria-label="A day around Cortina d'Ampezzo: six places in a 42.7 km round trip, then skip a stop and visit Vinigo first, and the trip becomes five stops and 44.8 km, ending on the phone handoff."><source src="demo.mp4" type="video/mp4" /></video>

A day around Cortina d'Ampezzo: six places in a 42.7 km round trip. Then skip a stop and visit Vinigo first, and the trip becomes five stops and 44.8 km. It ends on the iPhone QR handoff.

## A trip that changes with you

<div class="timeline"><article class="timeline-item">
  <div class="timeline-item-icon"><img class="inline-icon" src="/icons/search.svg" alt="" width="16" height="16"></div>
  <div class="timeline-item-card">
    <header><h3>Places you confirm</h3><span class="timeline-badge">Search</span><p class="timeline-subheader">One message for the whole trip</p></header>
    <div class="timeline-item-body"><p>Hermes searches each place and shows the matches with their type, locality, and distance from your start. Clear matches may be suggested; ambiguous or distant ones need your choice, and nothing is added until you confirm.</p></div>
  </div>
</article>


<article class="timeline-item">
  <div class="timeline-item-icon"><img class="inline-icon" src="/icons/code.svg" alt="" width="16" height="16"></div>
  <div class="timeline-item-card">
    <header><h3>Roads, not straight lines</h3><span class="timeline-badge">SolverForge</span><p class="timeline-subheader">One list variable over every remaining visit</p></header>
    <div class="timeline-item-body"><p>solverforge-maps builds the road graph; the same graph supplies the travel-time matrix and each hop's geometry. The engine minimizes driving time while a fixed next visit, a fixed destination, and "before" rules hold, and results are labelled best-found, not proven optimal.</p></div>
  </div>
</article>


<article class="timeline-item">
  <div class="timeline-item-icon"><img class="inline-icon" src="/icons/edit.svg" alt="" width="16" height="16"></div>
  <div class="timeline-item-card">
    <header><h3>Repair, not restart</h3><span class="timeline-badge">Edits</span><p class="timeline-subheader">Skip a stop, choose the first visit, add a place, finish elsewhere</p></header>
    <div class="timeline-item-body"><p>The trip is repaired around what you said, keeping visited stops, the next visit, and your ordering rules. The result explains which visits were added, removed, or moved and how the driving time changed, and an older solve never overwrites a newer edit.</p></div>
  </div>
</article>


<article class="timeline-item">
  <div class="timeline-item-icon"><img class="inline-icon" src="/icons/phone.svg" alt="" width="16" height="16"></div>
  <div class="timeline-item-card">
    <header><h3>Take it with you</h3><span class="timeline-badge">Handoff</span><p class="timeline-subheader">Google Maps, Apple Maps, OpenStreetMap</p></header>
    <div class="timeline-item-body"><p>Open the itinerary in a maps app, or pick iPhone or Android and scan the single QR code on screen. A trip longer than the app accepts in one link is split into parts instead of dropping stops.</p></div>
  </div>
</article></div>

## Screenshots

<div class="gallery"><img src="places.png" loading="lazy" decoding="async" alt="Hermes asking which Darsena is meant, with three matches and their distance from the start" />
<img src="trip.png" loading="lazy" decoding="async" alt="The route pane beside the chat: four stops on Milan's roads, 22 min and 14.6 km, 7 min shorter than the order given" />
<img src="repaired.png" loading="lazy" decoding="async" alt="The trip repaired after a before rule, with the two stops that changed position listed" />
<img src="handoff.png" loading="lazy" decoding="async" alt="Google Maps and Apple Maps links and one QR code that opens the Apple Maps app" /></div>

## Links

<div class="github-card"><a href="https://github.com/blackopsrepl/hermes-solverforge-routing">blackopsrepl/hermes-solverforge-routing</a></div>

<a class="button" href="https://github.com/blackopsrepl/hermes-solverforge-routing" target="_blank"><img class="inline-icon" src="/icons/github.svg" alt="" width="16" height="16" /> Source and setup</a>
<a class="button" href="https://hermes-agent.nousresearch.com/marketplace/solverforge-routing" target="_blank"><img class="inline-icon" src="/icons/globe.svg" alt="" width="16" height="16" /> Hermes Marketplace</a>
<a class="button" href="https://solverforge.org/use-cases/hermes-routing/" target="_blank"><img class="inline-icon" src="/icons/globe.svg" alt="" width="16" height="16" /> On solverforge.org</a>
