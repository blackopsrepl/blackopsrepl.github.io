---
title: "SolverForge Planner"
date: 2026-11-05
draft: false
description: "A Hermes Agent plugin that plans your tasks into your week around your meetings and deadlines, and writes nothing until you approve it"
tags: ["Python", "Rust", "AI Agents", "Optimization", "SolverForge", "Hackathon"]
---

<div class="lead"><p>Tell Hermes what you need to get done. A SolverForge constraint solver fits it into your week around your meetings and deadlines, and the plan goes on your calendar only after you say yes.</p></div>

Ask a language model to schedule a week and you get something plausible: a deadline quietly missed, a task on top of a meeting, work after hours. This plugin gives Hermes Agent a real planner. Hermes pulls your calendar, the engine places every task into free working time, and a score of `0hard` means no hard rule is broken. When something cannot fit, you are told which task and why. The plugin is listed in the [Hermes Marketplace](https://hermes-agent.nousresearch.com/marketplace/solverforge-planner).

<div class="keyword-list"><span class="keyword-pill"><img class="inline-icon" src="/icons/code.svg" alt="" width="16" height="16">SolverForge engine</span>
<span class="keyword-pill"><img class="inline-icon" src="/icons/list.svg" alt="" width="16" height="16">15 Hermes tools</span>
<span class="keyword-pill"><img class="inline-icon" src="/icons/lock.svg" alt="" width="16" height="16">Approval before every write</span>
<span class="keyword-pill"><img class="inline-icon" src="/icons/globe.svg" alt="" width="16" height="16">Google Calendar and Microsoft 365</span>
<span class="keyword-pill"><img class="inline-icon" src="/icons/download.svg" alt="" width="16" height="16">Checksum-pinned engine</span></div>

## See it plan a week

<video controls preload="metadata" playsinline poster="cover.png" aria-label="A Hermes Desktop session on a calendar with 14 meetings: four tasks placed at 0hard, approved, and pushed to Google Calendar; asking again adds nothing."><source src="demo.mp4" type="video/mp4" /></video>

A real Hermes Desktop session on a calendar with 14 meetings. Four tasks are placed at `0hard`, approved, and pushed to Google Calendar; asking again adds nothing.

## A planner Hermes can call

<div class="timeline"><article class="timeline-item">
  <div class="timeline-item-icon"><img class="inline-icon" src="/icons/comment.svg" alt="" width="16" height="16"></div>
  <div class="timeline-item-card">
    <header><h3>Ask in plain words</h3><span class="timeline-badge">Hermes</span><p class="timeline-subheader">Durations, deadlines, task order, working and focus hours</p></header>
    <div class="timeline-item-body"><p>"Must be done by Wednesday 6pm" is a hard deadline, "ideally by Thursday" a soft one, "only after the deck is done" a task order. Hermes asks for anything missing, solves, and shows a plan card in the chat with the score, your busy time, and the proposed blocks; in Hermes Desktop the week opens in a pane beside the chat.</p></div>
  </div>
</article>


<article class="timeline-item">
  <div class="timeline-item-icon"><img class="inline-icon" src="/icons/code.svg" alt="" width="16" height="16"></div>
  <div class="timeline-item-card">
    <header><h3>The engine</h3><span class="timeline-badge">SolverForge</span><p class="timeline-subheader">Fourteen constraints, one start slot per task</p></header>
    <div class="timeline-item-body"><p>Working hours, meetings, deadlines, task order, and earliest starts are hard rules. After that the solver places as much as it can, most important first, keeps soft deadlines, then keeps demanding work in your focus window with a break after it. The engine is a Rust binary that runs once per solve, with no network.</p></div>
  </div>
</article>


<article class="timeline-item">
  <div class="timeline-item-icon"><img class="inline-icon" src="/icons/lock.svg" alt="" width="16" height="16"></div>
  <div class="timeline-item-card">
    <header><h3>Nothing written without you</h3><span class="timeline-badge">Approval</span><p class="timeline-subheader">The prompt lists the exact blocks</p></header>
    <div class="timeline-item-body"><p>Applying a plan or unscheduling a task goes through Hermes's approval prompt. A plan remembers what it was solved from: if a task or your settings change before you apply, the apply is refused and Hermes solves again, and a meeting in the latest calendar pull that overlaps a block stops the apply too.</p></div>
  </div>
</article>


<article class="timeline-item">
  <div class="timeline-item-icon"><img class="inline-icon" src="/icons/globe.svg" alt="" width="16" height="16"></div>
  <div class="timeline-item-card">
    <header><h3>On your calendar, never twice</h3><span class="timeline-badge">Sync</span><p class="timeline-subheader">Your own calendar tool, the planner's own events</p></header>
    <div class="timeline-item-body"><p>The planner keeps its own local calendar, also written as a <code>planner.ics</code> you can subscribe to. Hermes pushes the plan to your cloud calendar with the calendar tool you already use. Every block has a fixed event ID, so pushing twice adds nothing, and your own events are never changed.</p></div>
  </div>
</article></div>

## Screenshots

<div class="gallery"><img src="pane.png" loading="lazy" decoding="async" alt="Hermes Desktop with the plan card in the chat and the Planner pane beside it, showing the proposal over the week's meetings" />
<img src="approval.png" loading="lazy" decoding="async" alt="Hermes asking for approval to put four blocks on the planner's calendar, each listed with its day and time" />
<img src="applied.png" loading="lazy" decoding="async" alt="The four blocks applied, an .ics to import, and the week in the Planner pane" />
<img src="tasks.png" loading="lazy" decoding="async" alt="The Tasks tab: four tasks on the calendar by day with duration, priority, and deadline" /></div>

## Links

<div class="github-card"><a href="https://github.com/blackopsrepl/hermes-solverforge-planner">blackopsrepl/hermes-solverforge-planner</a></div>

<a class="button" href="https://github.com/blackopsrepl/hermes-solverforge-planner" target="_blank"><img class="inline-icon" src="/icons/github.svg" alt="" width="16" height="16" /> Source and setup</a>
<a class="button" href="https://hermes-agent.nousresearch.com/marketplace/solverforge-planner" target="_blank"><img class="inline-icon" src="/icons/globe.svg" alt="" width="16" height="16" /> Hermes Marketplace</a>
<a class="button" href="https://solverforge.org/use-cases/hermes-planner/" target="_blank"><img class="inline-icon" src="/icons/globe.svg" alt="" width="16" height="16" /> On solverforge.org</a>
