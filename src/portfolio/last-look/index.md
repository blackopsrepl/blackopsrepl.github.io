---
title: "Last Look"
date: 2026-12-10
draft: false
description: "A museum heist game where SolverForge plans the night watch."
tags: ["Rust", "Godot", "Optimization", "SolverForge"]
---

<div class="lead"><p>Cordelia has two jewels to steal and a handful of coins to get past the night watch. Throw a coin, wait for a guard to leave his post, and slip through the door before he comes back.</p></div>

Last Look is a short top-down stealth game for Linux and Windows, built with Godot and Rust. Practice mode walks you through your first throw and gives you room to try again if the door closes.

<div class="keyword-list"><span class="keyword-pill"><img class="inline-icon" src="/icons/code.svg" alt="" width="16" height="16">Godot and Rust</span>
<span class="keyword-pill"><img class="inline-icon" src="/icons/list.svg" alt="" width="16" height="16">SolverForge guard planning</span>
<span class="keyword-pill"><img class="inline-icon" src="/icons/music.svg" alt="" width="16" height="16">Synthesized soundtrack</span></div>

## How the watch works

<div class="timeline"><article class="timeline-item">
  <div class="timeline-item-icon"><img class="inline-icon" src="/icons/list.svg" alt="" width="16" height="16"></div>
  <div class="timeline-item-card">
    <header><h3>One plan for all three guards</h3><span class="timeline-badge">SolverForge</span><p class="timeline-subheader">New assignments every three seconds</p></header>
    <div class="timeline-item-body"><p>The solver weighs how long each room has gone unwatched, how far the guards would have to walk, and which of them heard a coin land. Your throw can pull a guard off a door you need.</p></div>
  </div>
</article>

<article class="timeline-item">
  <div class="timeline-item-icon"><img class="inline-icon" src="/icons/eye.svg" alt="" width="16" height="16"></div>
  <div class="timeline-item-card">
    <header><h3>A found coin becomes evidence</h3><span class="timeline-badge">Stealth</span><p class="timeline-subheader">The watch pays more attention to the room</p></header>
    <div class="timeline-item-body"><p>When a guard bags a coin, the room draws more attention for the rest of the run and later throws are less effective. The same distraction gets harder to pull off twice.</p></div>
  </div>
</article></div>

## Screenshots

<div class="gallery"><img src="practice-aim.png" loading="lazy" decoding="async" alt="Cordelia aims a coin from the west hall in practice mode" />
<img src="practice-heist.png" loading="lazy" decoding="async" alt="Cordelia in the museum while the guards hold their posts" /></div>

## Play Last Look

<div class="github-card"><a href="https://github.com/SolverForge/last-look">SolverForge/last-look</a></div>

<a class="button" href="https://github.com/SolverForge/last-look/releases/latest" target="_blank" rel="noopener noreferrer"><img class="inline-icon" src="/icons/download.svg" alt="" width="16" height="16" /> Download for Linux or Windows</a>
