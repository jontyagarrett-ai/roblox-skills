# Roblox Skills for Claude Code — 106 AI Skills for Roblox Game Development

> A curated pack of **Claude Code / Claude Agent skills** covering the full **Roblox game development lifecycle** — from game ideas and Luau architecture to monetization, retention, live ops, security, and Roblox Studio MCP workflows. Includes a **vertical-slice workflow** (PRD → issues → triage) that stops the AI from trying to build a whole game in one broken pass.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-106-blue.svg)](#skill-catalog)
[![Made for Roblox](https://img.shields.io/badge/platform-Roblox-red.svg)](https://create.roblox.com/)
[![Luau](https://img.shields.io/badge/language-Luau-000080.svg)](https://luau.org/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

If you are building **Roblox games with AI** — using **Claude Code**, the **Claude Agent SDK**, or the **Roblox Studio MCP** — this repository gives your agent battle-tested, domain-specific expertise. Each skill is a focused `SKILL.md` playbook that Claude loads on demand to design, build, review, and ship better Roblox experiences.

---

## Table of Contents

- [Why this repo](#why-this-repo)
- [What is a Claude Code skill?](#what-is-a-claude-code-skill)
- [Installation](#installation)
- [⚠️ Required first step: run `setup-roblox-skills`](#️-required-first-step-run-setup-roblox-skills-in-every-project)
- [Quick start](#quick-start)
- [Skill catalog](#skill-catalog)
- [How the skills fit together](#how-the-skills-fit-together)
- [Use cases](#use-cases)
- [Contributing](#contributing)
- [License](#license)
- [Keywords](#keywords)

---

## Why this repo

Generic AI assistants know a little about everything. Roblox development rewards deep, specific knowledge: **server-authoritative economies**, **mobile-first UX**, **retention loops**, **Luau architecture**, **DataStore persistence**, **exploit-resistant remotes**, and **discovery/CTR optimization**. These skills encode that knowledge so your AI agent behaves like a seasoned Roblox studio team.

**Highlights:**

- 🎮 **End-to-end coverage** — idea → prototype → live ops, one skill per discipline.
- 🧠 **Best-practice playbooks** — retention, monetization, and mobile-first rules baked in.
- 🔒 **Security-first** — anti-dupe, anti-exploit, Creator Store asset auditing, server authority.
- 📱 **Mobile-first** — most Roblox players are on phones; every skill respects that.
- 🛠️ **Roblox Studio MCP aware** — skills know how to inspect, edit, and playtest through Studio MCP.
- 💸 **Fair monetization** — designed to grow revenue without pay-to-win.

## What is a Claude Code skill?

A **skill** is a Markdown file (`SKILL.md`) with YAML frontmatter (`name`, `description`) and a body of instructions. When your task matches a skill's `description`, [Claude Code](https://claude.com/claude-code) automatically loads it and follows its guidance. Skills are model-portable, human-readable, and easy to version-control — no code required.

## Installation

Clone the repository into your Claude Code skills directory.

**Per-project skills** (recommended for a specific game):

```bash
git clone https://github.com/AshExplained/roblox-skills.git .claude/skills/roblox-skills
```

**User-level skills** (available in every project):

```bash
# macOS / Linux
git clone https://github.com/AshExplained/roblox-skills.git ~/.claude/skills/roblox-skills

# Windows (PowerShell)
git clone https://github.com/AshExplained/roblox-skills.git "$env:USERPROFILE\.claude\skills\roblox-skills"
```

Each subfolder contains one `SKILL.md`. Claude Code discovers the skills automatically once they're installed.

## ⚠️ Required first step: run `setup-roblox-skills` in every project

**Before anything else — and once per game project — run [`setup-roblox-skills`](setup-roblox-skills/SKILL.md).**

```
setup-roblox-skills
```

Installing the skills only makes them *available*. This setup step is what makes Claude **use them correctly every time**: it injects a `## Roblox Skills` block into your project's `CLAUDE.md` containing the lifecycle map, every skill's purpose/use-case/trigger words, the next-skill routing, and your tracker/design config. Because it lives in `CLAUDE.md`, Claude reads it at the start of **every** session — so it always knows which skill to reach for and what to run next, instead of guessing.

Skip this step and the skills still load, but Claude won't have the lifecycle context that keeps it building in vertical slices and routing between skills. Re-run it only if you change trackers or want to refresh the block.

> Reminder: `setup-roblox-skills` writes only planning config to `CLAUDE.md`. Your game's Luau code stays in the Roblox cloud experience — see [Git tracks planning, not code](#how-the-skills-fit-together).

## Quick start

After setup, just describe what you want in natural language. Claude picks the right skill:

- *"Give me 3 mobile-first Roblox simulator ideas with fair monetization."* → `roblox-game-ideas`
- *"Design a server-authoritative currency system that resists dupes."* → `roblox-security-economy`
- *"Review this Creator Store model before I insert it."* → `roblox-creator-store-security-audit`
- *"Take this concept from idea to launch."* → `roblox-game-development-lifecycle` (routes to the right specialists)

## Skill catalog

All 106 skills, grouped by phase of the **Roblox game development lifecycle (GDLC)**. Start with `setup-roblox-skills` (see above), then the umbrella `roblox-game-development-lifecycle` router.

### 🚀 Orchestration & Strategy

| Skill | What it does |
|-------|--------------|
| [`roblox-game-development-lifecycle`](roblox-game-development-lifecycle/SKILL.md) | Umbrella entrypoint that routes broad requests to the right specialist by GDLC phase. |
| [`roblox-game-ideas`](roblox-game-ideas/SKILL.md) | Generate and score game concepts for retention, social, monetization, and mobile fit. |
| [`roblox-genre-patterns`](roblox-genre-patterns/SKILL.md) | Genre-specific design patterns: simulator, tycoon, obby, RPG, tower defense, and more. |

### 🏗️ Architecture & Code

| Skill | What it does |
|-------|--------------|
| [`roblox-luau-architecture`](roblox-luau-architecture/SKILL.md) | ModuleScript/service boundaries, client-server flow, RemoteEvents, ReplicatedStorage. |
| [`roblox-code-maintenance-refactor`](roblox-code-maintenance-refactor/SKILL.md) | Safe refactoring, dead code removal, module boundaries, long-term codebase health. |
| [`roblox-datastore-persistence`](roblox-datastore-persistence/SKILL.md) | Save/load schemas, migrations, autosave, profile locking, data-loss debugging. |
| [`roblox-debugging-bugfix`](roblox-debugging-bugfix/SKILL.md) | Root-cause debugging through Studio MCP with post-fix verification. |
| [`roblox-studio-workflow`](roblox-studio-workflow/SKILL.md) | Safe, productive Roblox Studio MCP usage for inspecting, editing, and playtesting. |

### ⚔️ Gameplay Systems

| Skill | What it does |
|-------|--------------|
| [`roblox-combat-systems`](roblox-combat-systems/SKILL.md) | Melee/ranged/abilities, hit detection, damage validation, exploit-resistant remotes. |
| [`roblox-quest-progression-systems`](roblox-quest-progression-systems/SKILL.md) | Quests, achievements, collections, prestige, daily/weekly goals tied to retention. |
| [`roblox-social-systems`](roblox-social-systems/SKILL.md) | Parties, clans, gifting, trading, co-op, leaderboards, safe player-to-player value. |
| [`roblox-world-level-design`](roblox-world-level-design/SKILL.md) | Worlds, hubs, zones, obbies, arenas, spawns, and text-free player guidance. |

### 🎨 UX, UI & Feel

| Skill | What it does |
|-------|--------------|
| [`roblox-game-ux`](roblox-game-ux/SKILL.md) | HUDs, menus, onboarding, mobile controls, and retention-aware progression surfaces. |
| [`roblox-ui-implementation`](roblox-ui-implementation/SKILL.md) | ScreenGui, mobile-safe layouts, UI state controllers, shop and reward panels. |
| [`roblox-animation-audio-feedback`](roblox-animation-audio-feedback/SKILL.md) | Animation, audio, VFX, reward juice, and satisfying loop feedback without perf cost. |
| [`roblox-localization-accessibility`](roblox-localization-accessibility/SKILL.md) | Text scaling, language-ready copy, contrast, and readable, low-text onboarding. |

### 💰 Economy & Monetization

| Skill | What it does |
|-------|--------------|
| [`roblox-economy-balancing`](roblox-economy-balancing/SKILL.md) | Currency sources/sinks, pricing, reward curves, inflation control, fair pacing. |
| [`roblox-monetization-optimization`](roblox-monetization-optimization/SKILL.md) | Game passes, developer products, bundles, pricing ladders, conversion experiments. |
| [`roblox-retention-monetization`](roblox-retention-monetization/SKILL.md) | Daily rewards, content pacing, events, and anti-pay-to-win strategy. |
| [`roblox-security-economy`](roblox-security-economy/SKILL.md) | Currency, inventory, trading, anti-dupe logic, receipt handling, server authority. |

### 🔒 Security & Compliance

| Skill | What it does |
|-------|--------------|
| [`roblox-creator-store-security-audit`](roblox-creator-store-security-audit/SKILL.md) | Audit Toolbox/Creator Store assets for malicious or risky scripts before trusting them. |
| [`roblox-policy-compliance`](roblox-policy-compliance/SKILL.md) | Community Standards, ad rules, gacha odds disclosure, IP, privacy, pre-publish checks. |
| [`roblox-admin-tools-observability`](roblox-admin-tools-observability/SKILL.md) | Safe admin tools, moderation commands, audit logs, and operational dashboards. |

### 📈 Growth, Publishing & Live Ops

| Skill | What it does |
|-------|--------------|
| [`roblox-publishing-discovery`](roblox-publishing-discovery/SKILL.md) | Icon, thumbnail, name, store copy, and CTR/first-impression optimization. |
| [`roblox-thumbnail-lab`](roblox-thumbnail-lab/SKILL.md) | Research a niche, make Home thumbnails and icons from game assets (Blender scripts), and compare them in a phone/desktop Home preview. From [Oddblock Studios](https://github.com/ralstonraphael/oddblock-skills) (MIT). |
| [`roblox-growth-marketing`](roblox-growth-marketing/SKILL.md) | Launch campaigns, sponsored ads, trailers, influencer outreach, acquisition funnels. |
| [`roblox-analytics-instrumentation`](roblox-analytics-instrumentation/SKILL.md) | Retention funnels, event logging, monetization conversion, A/B test planning, KPIs. |
| [`roblox-liveops-roadmap`](roblox-liveops-roadmap/SKILL.md) | Update cadence, events, retention milestones, and release-ready task sequencing. |
| [`roblox-release-operations`](roblox-release-operations/SKILL.md) | Pre-publish checklists, smoke tests, release notes, rollback plans, monitoring. |
| [`roblox-community-ops`](roblox-community-ops/SKILL.md) | Feedback triage, bug reports, sentiment review, community-to-roadmap conversion. |

### ⚡ Performance & QA

| Skill | What it does |
|-------|--------------|
| [`roblox-performance-optimization`](roblox-performance-optimization/SKILL.md) | Mobile frame rate, memory, instance count, physics, particles, streaming, leaks. |
| [`roblox-mobile-playtest`](roblox-mobile-playtest/SKILL.md) | Device simulator checks, touch controls, safe areas, thumb zones, readability. |
| [`roblox-playtest-qa`](roblox-playtest-qa/SKILL.md) | First-session fun, console errors, progression, social hooks, and exploit-sensitive flows. |
| [`roblox-asset-pipeline`](roblox-asset-pipeline/SKILL.md) | Creator Store search, generated meshes/materials, thumbnails, and asset budgets. |

### 🧭 Setup & Vertical-Slice Workflow

| Skill | What it does |
|-------|--------------|
| [`setup-roblox-skills`](setup-roblox-skills/SKILL.md) | Injects a `## Roblox Skills` block into your project's `CLAUDE.md` — the lifecycle map, every skill's purpose/use-case/triggers, and next-step routing. Run once per game project. |
| [`roblox-to-prd`](roblox-to-prd/SKILL.md) | Turns a chosen concept into a short, buildable game design brief (PRD). |
| [`roblox-to-issues`](roblox-to-issues/SKILL.md) | Breaks a PRD into small, independently **playtestable vertical slices** — the fix for "build the whole game at once and everything's broken." |
| [`roblox-triage`](roblox-triage/SKILL.md) | Moves slices and bugs through a state machine so only fully-specified, playtestable work gets built. |

### 🧩 Cross-cutting Utilities

| Skill | What it does |
|-------|--------------|
| [`handoff`](handoff/SKILL.md) | Compacts a long session into a durable handoff doc for the next session/agent. |
| [`zoom-out`](zoom-out/SKILL.md) | Maps an unfamiliar area and its callers before you change it. |
| [`write-a-skill`](write-a-skill/SKILL.md) | Authors a new skill with proper structure and triggers. |

### 🧱 Oddblock: Roblox Art, Pets & Content

From [Oddblock Studios](https://github.com/ralstonraphael/oddblock-skills) (MIT). Each folder keeps its LICENSE and an ATTRIBUTION.md.

| Skill | What it does |
|-------|--------------|
| [`consistent-roblox-icons`](consistent-roblox-icons/SKILL.md) | Analyze an icon pack and create matching custom Roblox HUD, inventory, shop, or item icons. |
| [`depth-method`](depth-method/SKILL.md) | Generate local Depth Anything V2 maps from a reference image and use visible depth, traced outlines, and colours to build and check editable Blender props or original Roblox assets. |
| [`forma-roblox-modeling`](forma-roblox-modeling/SKILL.md) | Build a hard-surface Roblox prop, tool or vehicle from a reference or brief with Forma. Generate a numbered series of GLB models, compare side views and optionally finish the model in Blender for Studio. |
| [`roblox-animal-batch`](roblox-animal-batch/SKILL.md) | Build batches of original stylized Roblox animals in Blender from a count and theme, species list or visual references. |
| [`roblox-animation`](roblox-animation/SKILL.md) | Block and refine Roblox animation clips for characters, props and first-person viewmodels. |
| [`roblox-blocky-rig`](roblox-blocky-rig/SKILL.md) | Build articulated Roblox creatures or props from Parts. Set Motor6D pivots, diagnose gaps and stretching, and check a rig on a temporary copy in Roblox Studio. |
| [`roblox-cinematic-director`](roblox-cinematic-director/SKILL.md) | Write, direct, storyboard, animate, edit or critique Roblox and Blender cinematics. |
| [`roblox-one-prompt-pets`](roblox-one-prompt-pets/SKILL.md) | Designs and builds original stylized Roblox companion models in Blender from one brief. |
| [`roblox-pet-vfx`](roblox-pet-vfx/SKILL.md) | Design, build, or repair anime-style Roblox pet and creature VFX that grow out of moving anatomy. |
| [`roblox-preproduction`](roblox-preproduction/SKILL.md) | Turn Roblox gameplay references into a game concept, launch catalog, visual plan or storyboard for an upgrade loop. |
| [`roblox-stud-icons`](roblox-stud-icons/SKILL.md) | Draws original, editable Roblox cartoon UI icons and packs in SVG, with and without studs. |
| [`roblox-stud-ui`](roblox-stud-ui/SKILL.md) | Design chunky stud-pattern Roblox menus, shops and HUDs in Figma or a layered editor. |
| [`roblox-studded-textures`](roblox-studded-textures/SKILL.md) | Add raised square stud textures to existing 3D pets, props, vehicles or scenery in Blender for Roblox. |
| [`roblox-studio-tools`](roblox-studio-tools/SKILL.md) | Audit a Roblox Studio interface, spot layout collisions, and compare reference images with playtest screenshots. Includes GUI checks, a cross-platform image comparison and optional macOS window capture. |
| [`roblox-thumbnail-gfx`](roblox-thumbnail-gfx/SKILL.md) | Stage Roblox GFX shots from game assets in Blender. |
| [`roblox-vfx-flipbook`](roblox-vfx-flipbook/SKILL.md) | Draws and previews layered Roblox VFX with the White Layer Method in PhotoCraft. |
| [`roblox-voxel-boss`](roblox-voxel-boss/SKILL.md) | Design original voxel creatures and bosses for Roblox. |
| [`roblox-weapon-from-reference`](roblox-weapon-from-reference/SKILL.md) | Build and refine Roblox game weapons (and other 3D props) from reference images or a written idea, 1-to-1 with the reference, from a concept mockup and a measured reference-match loop (pixel tracing, overlay compares with IoU, smooth shading) through moving parts, export, Studio import, and firing or reload validation. |

### 🟠 Oddblock: Blender

From [Oddblock Studios](https://github.com/ralstonraphael/oddblock-skills), adapted from [arjun988/blender-skills](https://github.com/arjun988/blender-skills) (both MIT). Start with `blender-workflow-router` for multi-step jobs.

| Skill | What it does |
|-------|--------------|
| [`blender-animation`](blender-animation/SKILL.md) | Animate Blender characters, cameras, props, and mechanisms using keyframes, constraints, Graph Editor, NLA, and game-ready clip workflows after rigging when required. |
| [`blender-architectural-visualization`](blender-architectural-visualization/SKILL.md) | Create Blender architectural visualizations for interiors and exteriors with real-world scale, PBR materials, lighting, camera composition, and still or animation delivery. |
| [`blender-asset-optimization`](blender-asset-optimization/SKILL.md) | Optimize Blender production assets for polygon count, topology, UV efficiency, material count, naming, collections, and runtime performance before export. |
| [`blender-asset-qa`](blender-asset-qa/SKILL.md) | Perform the final Blender asset quality gate using viewport or render inspection, naming and topology audits, validation checklists, and a ship or no-ship verdict. |
| [`blender-camera-cinematography`](blender-camera-cinematography/SKILL.md) | Design Blender shots with lens choice, framing, composition, depth of field, camera movement, and cinematic visual language beyond basic render setup. |
| [`blender-character-art-direction`](blender-character-art-direction/SKILL.md) | Define Blender character archetypes, body types, roles, fantasy races, horror forms, and sci-fi character language before or during character and creature modeling. |
| [`blender-character-modeling`](blender-character-modeling/SKILL.md) | Model human and humanoid characters in Blender, including anatomy, faces, clothing, stylization, topology planning, and animation-ready meshes. |
| [`blender-cloth-simulation`](blender-cloth-simulation/SKILL.md) | Block, simulate, pin, collide, bake, and cache garments, capes, fabric, and cloth-driven props in Blender. |
| [`blender-collision-meshes`](blender-collision-meshes/SKILL.md) | Build game collision meshes in Blender, including convex hulls, capsules, simplified proxies, and Unity or Unreal naming such as UCX and UHX. |
| [`blender-compositing`](blender-compositing/SKILL.md) | Build Blender compositor workflows for render passes, beauty stacks, grading, glare, cleanup, and final delivery outputs after rendering. |
| [`blender-creature-modeling`](blender-creature-modeling/SKILL.md) | Model fantasy creatures, aliens, monsters, and animals in Blender with believable anatomy, movement-aware forms, and animation-ready structure. |
| [`blender-environment-modeling`](blender-environment-modeling/SKILL.md) | Build Blender environments, modular kits, buildings, terrain, architecture, and level geometry with game-ready spatial composition and reuse. |
| [`blender-export`](blender-export/SKILL.md) | Export Blender assets to FBX, GLTF/GLB, OBJ, USD, Alembic, Unity, Unreal Engine, or Godot with correct scale, axes, pivots, materials, animation, LODs, and collision. |
| [`blender-game-genre-direction`](blender-game-genre-direction/SKILL.md) | Adapt Blender environments and assets to gameplay readability for action, card or party, metroidvania, roguelike, narrative, open-world, puzzle-platformer, racing, sports, RPG, shooter, soulslike, stealth, strategy, simulation, or survival games. |
| [`blender-general-modeling`](blender-general-modeling/SKILL.md) | Create and edit general Blender geometry with Edit Mode, modifiers, blockouts, cleanup, and non-destructive scene organization. |
| [`blender-hair-grooming`](blender-hair-grooming/SKILL.md) | Create Blender hair and fur with curves, particle systems, Geometry Nodes, or real-time hair cards for characters and creatures. |
| [`blender-hard-surface-modeling`](blender-hard-surface-modeling/SKILL.md) | Model mechanical, manufactured, sci-fi, military, weapon, and industrial assets in Blender using boolean, bevel, panel, greeble, and precision hard-surface workflows. |
| [`blender-horror-direction`](blender-horror-direction/SKILL.md) | Direct horror aesthetics in Blender, including psychological, PSX, analog or found-footage, body, cosmic, folk, liminal, weirdcore, indie, mascot, and puppet horror. |
| [`blender-lighting`](blender-lighting/SKILL.md) | Light Blender scenes for games and cinematics using HDRIs, key-fill-rim rigs, volumetrics, practicals, horror lighting, and mood-driven illumination. |
| [`blender-lod-generation`](blender-lod-generation/SKILL.md) | Generate, name, budget, and validate game-ready Blender levels of detail. |
| [`blender-look-development`](blender-look-development/SKILL.md) | Iterate on a Blender asset's final visual read by coordinating materials, lighting, camera, and screenshot comparison. |
| [`blender-material-authoring`](blender-material-authoring/SKILL.md) | Author Blender PBR and stylized materials, procedural shaders, reusable surface recipes, and production shading for modeled assets and scenes. |
| [`blender-mood-direction`](blender-mood-direction/SKILL.md) | Establish mood and emotional presentation for Blender scenes using cozy, dark and gritty, brutalist, surreal dreamlike, neon retrofuturist, or noir direction. |
| [`blender-physics-simulation`](blender-physics-simulation/SKILL.md) | Build and bake Blender rigid-body, soft-body, constraint, debris, and destruction simulations. Do not use for cloth-specific work. |
| [`blender-procedural-modeling`](blender-procedural-modeling/SKILL.md) | Create reusable procedural Blender assets and scatter systems with Geometry Nodes or modifier-driven generation. |
| [`blender-prop-modeling`](blender-prop-modeling/SKILL.md) | Model grounded everyday and hero props in Blender, including furniture, tools, household objects, kitbash parts, and readable game props. |
| [`blender-rendering`](blender-rendering/SKILL.md) | Configure and produce Blender renders with Cycles or Eevee, including sampling, denoising, passes, color management, output settings, and render optimization. |
| [`blender-retopology`](blender-retopology/SKILL.md) | Retopologize Blender meshes into efficient quad-dominant, deformation-ready, game-ready topology after sculpting or high-poly modeling. |
| [`blender-rigging`](blender-rigging/SKILL.md) | Rig Blender characters, creatures, props, and machines with armatures, IK/FK, constraints, weight painting, drivers, and deformation controls before animation. |
| [`blender-scene-assembly`](blender-scene-assembly/SKILL.md) | Assemble large Blender scenes using collections, linking, overrides, modular sets, streaming-friendly organization, and reusable level structure. |
| [`blender-sculpting`](blender-sculpting/SKILL.md) | Sculpt organic or hard-surface detail in Blender with Dyntopo, multiresolution, brushes, alphas, wrinkles, and damage before retopology or baking. |
| [`blender-set-dressing`](blender-set-dressing/SKILL.md) | Place Blender props and environmental details for storytelling, composition, density, navigation clarity, and readable narrative clusters. |
| [`blender-style-direction`](blender-style-direction/SKILL.md) | Apply a specific visual style to Blender assets or scenes, including anime, cartoon, chibi, comic, hand-painted, HD-2D, isometric, low-poly, manga, painterly, pixel art, realistic, retro, stylized, vector, console-era, or voxel looks. |
| [`blender-texture-baking`](blender-texture-baking/SKILL.md) | Bake and prepare Blender texture atlases, normal, AO, curvature, roughness, packed maps, decals, and engine-ready texture outputs. |
| [`blender-uv-unwrapping`](blender-uv-unwrapping/SKILL.md) | Create production UVs in Blender, including seam placement, packing, texel density, UDIMs, lightmap UVs, and modular layouts before texturing or export. |
| [`blender-vegetation-modeling`](blender-vegetation-modeling/SKILL.md) | Create game-ready Blender vegetation including trees, plants, grass cards, canopy LODs, leaf atlases, and wind-ready foliage. |
| [`blender-vehicle-modeling`](blender-vehicle-modeling/SKILL.md) | Model cars, trucks, aircraft, ships, boats, mechs, and transit assets in Blender with accurate proportions, panel flow, object splits, and game LOD planning. |
| [`blender-visual-effects`](blender-visual-effects/SKILL.md) | Create Blender visual effects including smoke, fire, particles, trails, volumes, procedural FX, and game or cinematic effect setups. |
| [`blender-workflow-router`](blender-workflow-router/SKILL.md) | Route any Blender asset, scene, animation, rendering, or export request to the smallest useful set of Blender skills. |
| [`blender-world-direction`](blender-world-direction/SKILL.md) | Define Blender world and setting language for fantasy, science fiction, punk, historical, apocalyptic, dystopian, and biome-driven environments. |

### 🛠️ Oddblock: Video, Writing & Other Tools

From [Oddblock Studios](https://github.com/ralstonraphael/oddblock-skills) (MIT).

| Skill | What it does |
|-------|--------------|
| [`chat-voice`](chat-voice/SKILL.md) | Draft or shorten a casual Discord, Slack or group chat message. |
| [`de-slop`](de-slop/SKILL.md) | Rewrite, edit, or generate prose and interface copy that is direct, specific, concise, and free of common AI-writing habits. |
| [`edit-video`](edit-video/SKILL.md) | Turn a supplied recording into a finished edit or vertical clip. |
| [`industrial-equipment-from-reference`](industrial-equipment-from-reference/SKILL.md) | Build or refine industrial equipment from manufacturer photos and specifications into web-ready animated GLB assets, with source provenance, rigid-mechanism checks, and final runtime verification. |
| [`natural-browser-navigation`](natural-browser-navigation/SKILL.md) | Navigate and verify a website using visible browser controls. |
| [`video-analyze`](video-analyze/SKILL.md) | Read text from a local video, screen recording or blurry document photo on macOS. |
| [`yt`](yt/SKILL.md) | Find an answer in an accessible online video using captions, timed transcripts and selected frames. |

## How the skills fit together

```mermaid
flowchart TD
    Setup["⚙️ setup-roblox-skills<br/><i>run once · writes the CLAUDE.md routing block</i>"] --> Router
    Router["🧭 roblox-game-development-lifecycle<br/><i>umbrella router</i>"] --> P1

    P1["1 · Research"] --> P2["2 · Concept &amp; Core Loop"] --> Spec

    Spec["3 · Spec &amp; Slice<br/>roblox-to-prd → roblox-to-issues → roblox-triage"] --> Build
    Build["4–6 · Build ONE slice<br/><i>prototype · vertical slice · production</i>"] --> QA
    QA["7 · QA &amp; Security<br/><i>playtest in Studio</i>"] -->|"build next slice ↻"| Spec

    QA --> Soft["8 · Soft Launch"] --> Polish["9 · Polish &amp; Balance"] --> Launch["10 · Publish &amp; Launch"]
    Launch --> Live["11 · Live Ops"] --> Maint["12 · Maintenance &amp; Growth"]
    Live -.->|new content| Spec
    Maint -.->|new features / fixes| Spec

    Any["🧩 Standalone · usable at any phase<br/>handoff · zoom-out · write-a-skill"]

    classDef loop fill:#fff3e0,stroke:#e8890c,stroke-width:2px,color:#7a4a00;
    classDef entry fill:#ede7f6,stroke:#7e57c2,color:#3d2c6d;
    classDef util fill:#e3f2fd,stroke:#42a5f5,color:#0d47a1;
    class Spec,Build,QA loop;
    class Setup,Router entry;
    class Any util;
```

> The orange loop is the point: **spec → slice → build one piece → playtest → repeat.** Never build the whole game in one pass. Live Ops and Maintenance feed new work back into the same slice cycle.

Start broad, then go deep. The **`roblox-game-development-lifecycle`** skill acts as a router: describe a high-level goal ("build a new game", "make this profitable", "plan the roadmap") and it hands off to the right specialists for each phase — ideation, architecture, systems, UX, economy, security, QA, publishing, and live ops.

**Two things keep the AI on track:**

1. **Setup once.** Run [`setup-roblox-skills`](setup-roblox-skills/SKILL.md) in your game project. It writes a routing block into `CLAUDE.md` so every skill knows the lifecycle, its neighbors, and **ends by telling you which skill to run next** — each skill also carries a `## Next` tip for this.
2. **Build in vertical slices.** Instead of generating an entire game in one pass, go **concept → [`roblox-to-prd`](roblox-to-prd/SKILL.md) → [`roblox-to-issues`](roblox-to-issues/SKILL.md) → [`roblox-triage`](roblox-triage/SKILL.md) → build one slice → playtest → repeat.** Each slice cuts through client, server, remotes, data, and UI for one small player-facing capability that you can verify in Studio on its own.

> **Git tracks planning, not code.** Your game's Luau and instances live in the **Roblox cloud experience** and are edited through Studio MCP — they are never committed to Git. The tracker (GitHub issues or a local `roadmap/` folder) holds only planning artifacts: the roadmap, PRDs, slices, and UI design briefs.

Several core skills also carry battle-tested engineering discipline: [`roblox-debugging-bugfix`](roblox-debugging-bugfix/SKILL.md) builds a reproduction loop and ranks falsifiable hypotheses before touching a fix; [`roblox-game-ux`](roblox-game-ux/SKILL.md) produces an approved UI design brief before [`roblox-ui-implementation`](roblox-ui-implementation/SKILL.md) builds it; and [`roblox-luau-architecture`](roblox-luau-architecture/SKILL.md) applies the deep-module / deletion-test lens.

## Use cases

- **Solo developers** shipping their first Roblox game with an AI pair-programmer.
- **Studios** standardizing best practices across a team of AI agents.
- **Live games** planning updates, events, and monetization experiments.
- **Security reviews** of imported Creator Store assets and economy code.
- **Learning** modern Roblox design patterns, retention, and Luau architecture.

## Contributing

Contributions are welcome! New skills, refinements, and fixes all help. Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on skill structure, style, and pull requests.

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details. Use it freely in personal and commercial Roblox projects.

## Keywords

Roblox · Roblox game development · Roblox Studio · Luau · Claude Code · Claude Agent SDK · AI skills · Roblox Studio MCP · Roblox scripting · Roblox monetization · Roblox retention · Roblox game design · DataStore · RemoteEvents · server authority · anti-exploit · anti-dupe · Roblox economy · live ops · mobile-first games · game passes · developer products · Roblox UX · Roblox tycoon · Roblox simulator · Roblox obby · game development lifecycle · AI game development

---

<sub>Built for creators shipping games on Roblox with AI. Not affiliated with or endorsed by Roblox Corporation.</sub>
