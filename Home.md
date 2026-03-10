**Owner:** Team CS 462 – Roguelite Game Maker  
**Last updated:** March 9th, 2026  
**Status:** Alpha (March 2026)

# Roguelite Game Maker Wiki

Welcome to the central documentation hub for CS 462 — Team Roguelite Game Maker, Oregon State University.

## What is Roguelite Game Maker?

A web-based creation tool that lets you design, configure, and play-test roguelite-style games without writing code. The tool consists of two parts:

- **Frontend Editor** (React) — create assets and compose projects
- **Map Viewer** (Python/pygame) — interactive runtime for navigating node maps, previewing encounters, and testing card play

## Current Status — Alpha Demo (March 2026)

The core Create → Configure → Play loop is functional end-to-end.

**Completed:**
- Asset editor (cards, relics, potions, enemies)
- Project editor (pools, characters, acts)
- Run config export (`run_config.json`)
- Interactive PyGame map viewer (node-based map, encounters, and card-hand playtesting)
- Backend state persistence (session-based, auto-saves to Django DB)
- Hosted editor accessible at http://216.173.116.115/editor

**Up Next:**
- Full game logic in the backend
- User accounts and saved projects
- Web-based viewer (to replace the local PyGame runtime)

## Quick Links

###User Guide###
* [User Guide](https://github.com/Kyleafuller199/Roguelite_Game_Maker/blob/main/docs/Roguelite_Game_Maker___User_Guide.pdf)

**Required Pages:**
- [Project Overview and Goals](Project-Overview-and-Goals)
- [Team Standards for Development](Team-Standards-for-Development)
- [Requirements and Scope](Requirements-and-Scope)
- [System Design](System-Design)
- [Developer Setup and Project Conventions](Developer-Setup-and-Project-Conventions)
- [Decision Log](Decision-Log)
- [Release Plan and Notes](Release-Plan-and-Notes)
- [Handoff Reflection and Future Work](Handoff-Reflection-and-Future-Work)

**Recommended Pages:**
- [How it Works](How-it-Works)
- [Glossary](Glossary)
- [Release Notes](Release-Notes)
- [Technical Debt](Technical-Debt)

## Demo Checklist (Definition of Success)

- ✅ Core gameplay loop functions end-to-end
- ✅ Users can create assets and compose a playable game
- ✅ Run config exports correctly from the editor to the map viewer
- ✅ Hallway fights load enemies and cards from the exported JSON
- ✅ No critical crashes during demonstration