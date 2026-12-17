<!--
This is the canonical `## Roblox Skills` block that `setup-roblox-skills` injects
into a game project's CLAUDE.md. Inject it verbatim, trimming any skill whose
folder isn't installed. Update in place on re-run; never duplicate.
-->

## Roblox Skills

This project uses the Roblox skill pack. Route requests through these skills instead of improvising.

### Golden rule: build in vertical slices

Do **not** try to build a whole game (or a whole system) in one pass — that is the main cause of half-broken Roblox games. Turn a concept into a PRD (`roblox-to-prd`), slice it into small playtestable pieces (`roblox-to-issues`), and build one slice at a time, verifying each in a Studio playtest before the next. Valuable state (currency, inventory, purchases, rewards, progression) is server-authoritative from the first slice.

### Always suggest the next skill

At the **end of every skill**, tell the user what to run next based on the lifecycle below and the skill's own `## Next` section — e.g. "Done. Next: run `roblox-playtest-qa` to verify, or `roblox-to-issues` to slice the follow-up work." Never leave the user guessing where they are in the lifecycle.

### Lifecycle map

Run roughly in this order; loop back as needed. Don't scale content until the core loop, mobile usability, save/security basics, and retention signals are credible.

1. **Research** — `roblox-game-ideas`, `roblox-genre-patterns`, `roblox-growth-marketing`, `roblox-publishing-discovery`
2. **Concept & core loop** — `roblox-game-ideas`, `roblox-retention-monetization`, `roblox-economy-balancing`, `roblox-game-ux`
3. **Spec & slice** — `roblox-to-prd`, `roblox-to-issues`, `roblox-triage`
4. **Prototype** — `roblox-studio-workflow`, `roblox-luau-architecture`, `roblox-ui-implementation`, `roblox-world-level-design`, `roblox-asset-pipeline`
5. **Vertical slice** — `roblox-game-ux`, `roblox-animation-audio-feedback`, `roblox-datastore-persistence`, `roblox-quest-progression-systems`, `roblox-social-systems`
6. **Production** — `roblox-luau-architecture`, `roblox-combat-systems`, `roblox-quest-progression-systems`, `roblox-social-systems`, `roblox-datastore-persistence`, `roblox-security-economy`, `roblox-asset-pipeline`, `roblox-world-level-design`
7. **QA & security** — `roblox-playtest-qa`, `roblox-mobile-playtest`, `roblox-performance-optimization`, `roblox-debugging-bugfix`, `roblox-security-economy`, `roblox-creator-store-security-audit`, `roblox-policy-compliance`
8. **Soft launch** — `roblox-analytics-instrumentation`, `roblox-playtest-qa`, `roblox-mobile-playtest`, `roblox-release-operations`, `roblox-community-ops`
9. **Polish & balance** — `roblox-economy-balancing`, `roblox-animation-audio-feedback`, `roblox-game-ux`, `roblox-performance-optimization`, `roblox-code-maintenance-refactor`
10. **Publish & launch** — `roblox-publishing-discovery`, `roblox-thumbnail-lab`, `roblox-growth-marketing`, `roblox-policy-compliance`, `roblox-release-operations`
11. **Live ops** — `roblox-liveops-roadmap`, `roblox-analytics-instrumentation`, `roblox-community-ops`, `roblox-quest-progression-systems`, `roblox-monetization-optimization`
12. **Maintenance & growth** — `roblox-debugging-bugfix`, `roblox-code-maintenance-refactor`, `roblox-admin-tools-observability`, `roblox-community-ops`, `roblox-growth-marketing`, `roblox-monetization-optimization`

`roblox-game-development-lifecycle` is the umbrella — use it for broad requests ("build a game", "what next?") to find the current phase and route.

### Skill catalog — purpose · use when · triggers

**Orchestration & planning**

- **roblox-game-development-lifecycle** — umbrella router across the whole lifecycle. *Use when:* broad requests, or you're unsure which phase you're in. *Triggers:* "build a Roblox game", "what should we do next?", "idea to launch", "manage production", "plan the roadmap".
- **roblox-game-ideas** — generate, score, and (grilling mode) stress-test concepts and core loops. *Use when:* pitching concepts, choosing a direction, sharpening a loop. *Triggers:* "game idea", "pitch a concept", "improve the core loop", "grill this idea", "stress-test this plan".
- **roblox-genre-patterns** — genre-specific design patterns (simulator, tycoon, obby, RPG, tower defense…). *Use when:* applying proven patterns to a chosen genre. *Triggers:* "simulator", "tycoon", "obby", "genre patterns", "how do X games work?"

**Spec & slice workflow**

- **roblox-to-prd** — turn a concept/conversation into a short buildable PRD. *Use when:* locking a concept before building. *Triggers:* "write a PRD", "design brief", "turn this into a spec".
- **roblox-to-issues** — break a PRD/plan into small independently-playtestable vertical slices. *Use when:* you're about to build; stops "whole game at once". *Triggers:* "break into issues", "slice this", "make tickets", "what do we build first?"
- **roblox-triage** — move slices/bugs through a state machine so only fully-specified work gets built. *Use when:* deciding what's ready to build, reviewing bugs. *Triggers:* "triage", "is this ready to build?", "what needs attention?"

**Architecture & code**

- **roblox-luau-architecture** — module/service boundaries, client-server flow, remotes, deep modules. *Use when:* designing or refactoring code structure. *Triggers:* "architecture", "module boundaries", "RemoteEvents", "where should this script go?"
- **roblox-code-maintenance-refactor** — safe refactors, dead code, duplication, deepening opportunities. *Use when:* paying down tech debt without changing behavior. *Triggers:* "refactor", "clean up", "tech debt", "consolidate duplicate logic".
- **roblox-datastore-persistence** — save/load schemas, migrations, autosave, profile locking. *Use when:* anything must survive rejoin/shutdown. *Triggers:* "DataStore", "save data", "persistence", "data loss", "profile".
- **roblox-debugging-bugfix** — disciplined diagnosis: build a repro loop, rank hypotheses, fix, regression-test. *Use when:* something is broken/throwing/failing/flaky. *Triggers:* "debug", "diagnose", "broken", "error", "not working", "regression".
- **roblox-studio-workflow** — safe, productive Studio MCP use (inspect, edit, insert, playtest). *Use when:* connecting to or acting through Studio. *Triggers:* "connect to Studio", "playtest", "inspect the place", "edit scripts in Studio".

**Gameplay systems**

- **roblox-combat-systems** — melee/ranged/abilities, hit detection, damage validation, exploit-resistant remotes. *Use when:* building or reviewing combat. *Triggers:* "combat", "weapons", "abilities", "hit detection", "damage".
- **roblox-quest-progression-systems** — quests, achievements, collections, prestige, daily/weekly goals. *Use when:* building short- and long-term goals. *Triggers:* "quests", "achievements", "daily rewards", "progression", "unlocks".
- **roblox-social-systems** — parties, clans, gifting, trading, co-op, leaderboards. *Use when:* building player-to-player features. *Triggers:* "trading", "clans", "parties", "leaderboards", "co-op", "gifting".
- **roblox-world-level-design** — worlds, hubs, zones, obbies, arenas, spawns, text-free guidance. *Use when:* laying out spaces and player flow. *Triggers:* "level design", "world", "map", "hub", "zone layout", "spawn".

**UX, UI & feel**

- **roblox-game-ux** — design/critique UX and onboarding; **produce & approve the UI design artifact** before UI is built. *Use when:* making the experience clear/fast/touch-friendly, or before building any UI. *Triggers:* "UX", "onboarding", "design the UI", "mock this screen", "UI design".
- **roblox-ui-implementation** — build ScreenGui/HUDs/menus in Studio against an approved design. *Use when:* implementing UI. *Triggers:* "build the HUD", "make this menu", "shop panel", "implement UI".
- **roblox-animation-audio-feedback** — animation, audio, VFX, reward juice, satisfying feedback. *Use when:* improving feel without hurting mobile perf. *Triggers:* "game feel", "juice", "VFX", "sound effects", "feedback".
- **roblox-localization-accessibility** — text scaling, language-ready copy, contrast, readable low-text onboarding. *Use when:* broadening reach and readability. *Triggers:* "localization", "accessibility", "translate", "text scaling", "contrast".

**Economy & monetization**

- **roblox-economy-balancing** — currency sources/sinks, pricing, reward curves, inflation control. *Use when:* tuning progression math and economy. *Triggers:* "balance the economy", "pricing", "reward curve", "inflation".
- **roblox-monetization-optimization** — game passes, developer products, bundles, pricing ladders, conversion. *Use when:* growing revenue fairly. *Triggers:* "monetization", "game passes", "developer products", "increase revenue".
- **roblox-retention-monetization** — daily rewards, content pacing, events, anti-pay-to-win strategy. *Use when:* designing retention + fair monetization together. *Triggers:* "retention", "daily rewards", "content pacing", "anti pay-to-win".
- **roblox-security-economy** — currency/inventory/trading/purchases, anti-dupe, server authority, receipts. *Use when:* any valuable state or exploit surface. *Triggers:* "anti-exploit", "anti-dupe", "server authority", "secure the economy", "receipt".

**Security & compliance**

- **roblox-creator-store-security-audit** — audit Toolbox/Creator Store assets for malicious scripts before trusting them. *Use when:* importing or inserting third-party assets. *Triggers:* "is this asset safe?", "audit this model", "Toolbox", "free model".
- **roblox-policy-compliance** — Community Standards, ad rules, gacha odds disclosure, IP, privacy, pre-publish checks. *Use when:* checking platform risk before publishing. *Triggers:* "policy", "compliance", "allowed?", "gacha odds", "age rating".
- **roblox-admin-tools-observability** — safe admin/moderation tools, audit logs, operational dashboards. *Use when:* building admin/ops tooling. *Triggers:* "admin commands", "moderation tools", "audit log", "ops dashboard".

**Growth, publishing & live ops**

- **roblox-publishing-discovery** — icon, thumbnail, name, store copy, CTR/first-impression. *Use when:* preparing the store page. *Triggers:* "thumbnail", "icon", "game name", "store page", "improve CTR".
- **roblox-thumbnail-lab** — research a niche, build Home thumbnails and icons from game assets with Blender scripts, compare variants in a local Home feed preview. *Use when:* making or testing thumbnails/icons. *Triggers:* "make a thumbnail", "game icon", "thumbnail test", "compare thumbnails", "Home preview".
- **roblox-growth-marketing** — launch campaigns, sponsored ads, trailers, influencers, acquisition funnels. *Use when:* driving traffic. *Triggers:* "marketing", "ads", "trailer", "influencers", "launch campaign".
- **roblox-analytics-instrumentation** — retention funnels, event logging, conversion, A/B planning, KPIs. *Use when:* deciding what to measure or reviewing metrics. *Triggers:* "analytics", "funnel", "track events", "KPIs", "A/B test".
- **roblox-liveops-roadmap** — update cadence, events, retention milestones, release-ready task sequencing. *Use when:* planning ongoing updates for a live game. *Triggers:* "live ops", "roadmap", "update schedule", "event plan".
- **roblox-release-operations** — pre-publish checklists, smoke tests, release notes, rollback, monitoring. *Use when:* shipping a build. *Triggers:* "release", "publish checklist", "rollback plan", "release notes".
- **roblox-community-ops** — feedback triage, bug reports, sentiment, community-to-roadmap. *Use when:* managing players and feedback. *Triggers:* "community", "player feedback", "reviews", "Discord".

**Performance & QA**

- **roblox-performance-optimization** — mobile frame rate, memory, instance count, physics, streaming, leaks. *Use when:* the game is heavy or janky. *Triggers:* "performance", "lag", "frame rate", "optimize", "memory leak".
- **roblox-mobile-playtest** — device-simulator checks, touch, safe areas, thumb zones, readability. *Use when:* verifying the mobile experience. *Triggers:* "mobile playtest", "phone test", "touch controls", "safe area".
- **roblox-playtest-qa** — playtest for first-session fun, errors, progression, social, exploit-sensitive flows. *Use when:* verifying a slice or build works. *Triggers:* "playtest", "QA", "test the game", "does it work?"
- **roblox-asset-pipeline** — Creator Store search, generated meshes/materials, thumbnails, asset budgets. *Use when:* sourcing or generating assets. *Triggers:* "find assets", "generate a mesh", "insert a model", "asset budget".

**Cross-cutting utilities**

- **handoff** — write a durable handoff doc for the next session/agent. *Use when:* context is deep and work is about to switch. *Triggers:* "handoff", "summarize for next session".
- **zoom-out** — map an unfamiliar area before changing it. *Use when:* you don't know how a system fits together. *Triggers:* "zoom out", "big picture", "map this".
- **write-a-skill** — author a new skill for this pack. *Use when:* adding/editing a skill. *Triggers:* "write a skill", "create a skill".

**Oddblock: Roblox art, pets & content**

- **consistent-roblox-icons** — analyze an icon pack and create matching custom Roblox HUD, inventory, shop, or item icons. *Use when a user wants to extract a reusable icon style spec, write generation prompts, or review a batch for visual consistency at small UI sizes.*
- **depth-method** — generate local Depth Anything V2 maps from a reference image and use visible depth, traced outlines, and colours to build and check editable Blender props or original Roblox assets. *Use when asked for the Depth Method, a reference depth map, or a depth-guided Blender match.*
- **forma-roblox-modeling** — build a hard-surface Roblox prop, tool or vehicle from a reference or brief with Forma. Generate a numbered series of GLB models, compare side views and optionally finish the model in Blender for Studio.
- **roblox-animal-batch** — build batches of original stylized Roblox animals in Blender from a count and theme, species list or visual references. *Use for a consistent collection of studded pets, wildlife or creatures with distinct silhouettes, editable models, idle loops and small icons.*
- **roblox-animation** — block and refine Roblox animation clips for characters, props and first-person viewmodels. *Use for posing, contact, loop timing, Blender export and Studio playback markers.*
- **roblox-blocky-rig** — build articulated Roblox creatures or props from Parts. Set Motor6D pivots, diagnose gaps and stretching, and check a rig on a temporary copy in Roblox Studio.
- **roblox-cinematic-director** — write, direct, storyboard, animate, edit or critique Roblox and Blender cinematics. *Use for cutscene storytelling, character acting, suspense, boss entrances, reward reveals, timed animatics, cinematic sound design, ElevenLabs SFX, audio-only passes on existing cutscenes and interactive transitions back to play. For isolated animation clips, static renders or routine camera bugs, use a narrower workflow.*
- **roblox-one-prompt-pets** — designs and builds original stylized Roblox companion models in Blender from one brief. *Use for one-shot pet modeling, hatchable creatures, studded textures, expressive faces, rigid animation loops and multi-angle Blender previews.*
- **roblox-pet-vfx** — design, build, or repair anime-style Roblox pet and creature VFX that grow out of moving anatomy. *Use for natural skin emission, moving coats, species-specific particle emission, habitat and rarity variants, or a roster that looks like the same aura on every animal. For isolated UI effects or generic flipbook drawing, use a sprite workflow instead.*
- **roblox-preproduction** — turn Roblox gameplay references into a game concept, launch catalog, visual plan or storyboard for an upgrade loop. *Use before building to identify the player action, visible rewards, costs and open design choices.*
- **roblox-stud-icons** — draws original, editable Roblox cartoon UI icons and packs in SVG, with and without studs. *Use for a new icon subject, HUD or inventory symbols, matching a studded set, recolors, or batch PNG exports. Works offline with Python, without an image model.*
- **roblox-stud-ui** — design chunky stud-pattern Roblox menus, shops and HUDs in Figma or a layered editor. *Use for reusable buttons, touch layouts, transparent exports and 9-slice handoff to Studio.*
- **roblox-studded-textures** — add raised square stud textures to existing 3D pets, props, vehicles or scenery in Blender for Roblox. *Use for square stud spacing, selective smooth details, tileable height and normal maps, and baking surface relief onto an existing UV layout.*
- **roblox-studio-tools** — audit a Roblox Studio interface, spot layout collisions, and compare reference images with playtest screenshots. Includes GUI checks, a cross-platform image comparison and optional macOS window capture.
- **roblox-thumbnail-gfx** — stage Roblox GFX shots from game assets in Blender. *Use for manual posing, lighting, masked compositing and export of thumbnails, ads or icons. For a Home feed simulation, use roblox-thumbnail-lab.*
- **roblox-vfx-flipbook** — draws and previews layered Roblox VFX with the White Layer Method in PhotoCraft. *Use for anime lightning, impact bursts, slashes, auras, reward reveals, or other tintable particle flipbooks and their Studio setup.*
- **roblox-voxel-boss** — design original voxel creatures and bosses for Roblox. *Use for sharp grid silhouettes, recessed glow, voxel eyes, greedy meshing, weighted limb chains and export checks. Includes Python helpers for sampling the shape.*
- **roblox-weapon-from-reference** — build and refine Roblox game weapons (and other 3D props) from reference images or a written idea, 1-to-1 with the reference, from a concept mockup and a measured reference-match loop (pixel tracing, overlay compares with IoU, smooth shading) through moving parts, export, Studio import, and firing or reload validation. *Use for reference-matched guns, harpoons, launchers, bows, or melee weapons, any "make a 3D model from this image" request, and fixes for floating parts, missing barrels, faceted/cheap-looking models, and misaligned projectiles. For animation-only work, use roblox-animation.*

**Oddblock: Blender** (start with `blender-workflow-router` for multi-step jobs)

- **blender-animation** — animate Blender characters, cameras, props, and mechanisms using keyframes, constraints, Graph Editor, NLA, and game-ready clip workflows after rigging when required.
- **blender-architectural-visualization** — create Blender architectural visualizations for interiors and exteriors with real-world scale, PBR materials, lighting, camera composition, and still or animation delivery.
- **blender-asset-optimization** — optimize Blender production assets for polygon count, topology, UV efficiency, material count, naming, collections, and runtime performance before export.
- **blender-asset-qa** — perform the final Blender asset quality gate using viewport or render inspection, naming and topology audits, validation checklists, and a ship or no-ship verdict.
- **blender-camera-cinematography** — design Blender shots with lens choice, framing, composition, depth of field, camera movement, and cinematic visual language beyond basic render setup.
- **blender-character-art-direction** — define Blender character archetypes, body types, roles, fantasy races, horror forms, and sci-fi character language before or during character and creature modeling.
- **blender-character-modeling** — model human and humanoid characters in Blender, including anatomy, faces, clothing, stylization, topology planning, and animation-ready meshes.
- **blender-cloth-simulation** — block, simulate, pin, collide, bake, and cache garments, capes, fabric, and cloth-driven props in Blender.
- **blender-collision-meshes** — build game collision meshes in Blender, including convex hulls, capsules, simplified proxies, and Unity or Unreal naming such as UCX and UHX.
- **blender-compositing** — build Blender compositor workflows for render passes, beauty stacks, grading, glare, cleanup, and final delivery outputs after rendering.
- **blender-creature-modeling** — model fantasy creatures, aliens, monsters, and animals in Blender with believable anatomy, movement-aware forms, and animation-ready structure.
- **blender-environment-modeling** — build Blender environments, modular kits, buildings, terrain, architecture, and level geometry with game-ready spatial composition and reuse.
- **blender-export** — export Blender assets to FBX, GLTF/GLB, OBJ, USD, Alembic, Unity, Unreal Engine, or Godot with correct scale, axes, pivots, materials, animation, LODs, and collision. *Use only for delivery or import troubleshooting.*
- **blender-game-genre-direction** — adapt Blender environments and assets to gameplay readability for action, card or party, metroidvania, roguelike, narrative, open-world, puzzle-platformer, racing, sports, RPG, shooter, soulslike, stealth, strategy, simulation, or survival games.
- **blender-general-modeling** — create and edit general Blender geometry with Edit Mode, modifiers, blockouts, cleanup, and non-destructive scene organization. *Use when no more specific asset-modeling skill fits.*
- **blender-hair-grooming** — create Blender hair and fur with curves, particle systems, Geometry Nodes, or real-time hair cards for characters and creatures.
- **blender-hard-surface-modeling** — model mechanical, manufactured, sci-fi, military, weapon, and industrial assets in Blender using boolean, bevel, panel, greeble, and precision hard-surface workflows.
- **blender-horror-direction** — direct horror aesthetics in Blender, including psychological, PSX, analog or found-footage, body, cosmic, folk, liminal, weirdcore, indie, mascot, and puppet horror. *Use for horror-specific visual storytelling and atmosphere.*
- **blender-lighting** — light Blender scenes for games and cinematics using HDRIs, key-fill-rim rigs, volumetrics, practicals, horror lighting, and mood-driven illumination.
- **blender-lod-generation** — generate, name, budget, and validate game-ready Blender levels of detail. *Use when multiple mesh resolutions or distance-based performance targets are required.*
- **blender-look-development** — iterate on a Blender asset's final visual read by coordinating materials, lighting, camera, and screenshot comparison. *Use for look approval, not basic material construction alone.*
- **blender-material-authoring** — author Blender PBR and stylized materials, procedural shaders, reusable surface recipes, and production shading for modeled assets and scenes.
- **blender-mood-direction** — establish mood and emotional presentation for Blender scenes using cozy, dark and gritty, brutalist, surreal dreamlike, neon retrofuturist, or noir direction. *Use when atmosphere matters more than a specific modeling style.*
- **blender-physics-simulation** — build and bake Blender rigid-body, soft-body, constraint, debris, and destruction simulations. Do not use for cloth-specific work.
- **blender-procedural-modeling** — create reusable procedural Blender assets and scatter systems with Geometry Nodes or modifier-driven generation. *Use for rocks, roads, cables, vegetation, buildings, terrain, instancing, and parameterized node groups.*
- **blender-prop-modeling** — model grounded everyday and hero props in Blender, including furniture, tools, household objects, kitbash parts, and readable game props.
- **blender-rendering** — configure and produce Blender renders with Cycles or Eevee, including sampling, denoising, passes, color management, output settings, and render optimization.
- **blender-retopology** — retopologize Blender meshes into efficient quad-dominant, deformation-ready, game-ready topology after sculpting or high-poly modeling.
- **blender-rigging** — rig Blender characters, creatures, props, and machines with armatures, IK/FK, constraints, weight painting, drivers, and deformation controls before animation.
- **blender-scene-assembly** — assemble large Blender scenes using collections, linking, overrides, modular sets, streaming-friendly organization, and reusable level structure.
- **blender-sculpting** — sculpt organic or hard-surface detail in Blender with Dyntopo, multiresolution, brushes, alphas, wrinkles, and damage before retopology or baking.
- **blender-set-dressing** — place Blender props and environmental details for storytelling, composition, density, navigation clarity, and readable narrative clusters.
- **blender-style-direction** — apply a specific visual style to Blender assets or scenes, including anime, cartoon, chibi, comic, hand-painted, HD-2D, isometric, low-poly, manga, painterly, pixel art, realistic, retro, stylized, vector, console-era, or voxel looks.
- **blender-texture-baking** — bake and prepare Blender texture atlases, normal, AO, curvature, roughness, packed maps, decals, and engine-ready texture outputs. *Use after UVs; do not use for material look design alone.*
- **blender-uv-unwrapping** — create production UVs in Blender, including seam placement, packing, texel density, UDIMs, lightmap UVs, and modular layouts before texturing or export.
- **blender-vegetation-modeling** — create game-ready Blender vegetation including trees, plants, grass cards, canopy LODs, leaf atlases, and wind-ready foliage.
- **blender-vehicle-modeling** — model cars, trucks, aircraft, ships, boats, mechs, and transit assets in Blender with accurate proportions, panel flow, object splits, and game LOD planning.
- **blender-visual-effects** — create Blender visual effects including smoke, fire, particles, trails, volumes, procedural FX, and game or cinematic effect setups.
- **blender-workflow-router** — route any Blender asset, scene, animation, rendering, or export request to the smallest useful set of Blender skills. *Use first for multi-phase work, reference matching, or when the correct Blender specialty is unclear.*
- **blender-world-direction** — define Blender world and setting language for fantasy, science fiction, punk, historical, apocalyptic, dystopian, and biome-driven environments. *Use for setting-wide architecture, prop, material, and landmark coherence.*

**Oddblock: video, writing & other tools**

- **chat-voice** — draft or shorten a casual Discord, Slack or group chat message. *Use for team updates, requests for feedback, quick questions and texts to friends.*
- **de-slop** — rewrite, edit, or generate prose and interface copy that is direct, specific, concise, and free of common AI-writing habits. *Use for messages, documents, posts, reports, product copy, UI text, and reviews when the user asks to de-slop, humanize, tighten, simplify, remove AI tone, or reduce text clutter.*
- **edit-video** — turn a supplied recording into a finished edit or vertical clip. *Use for cutting pauses and duplicate takes, timing captions, reframing, audio cleanup and export checks.*
- **industrial-equipment-from-reference** — build or refine industrial equipment from manufacturer photos and specifications into web-ready animated GLB assets, with source provenance, rigid-mechanism checks, and final runtime verification. *Use for reference-matched machinery and product configurator assets, not general sci-fi props or engineering certification.*
- **natural-browser-navigation** — navigate and verify a website using visible browser controls. *Use when the user wants a walkthrough, a live UI check or a task performed directly through the site.*
- **video-analyze** — read text from a local video, screen recording or blurry document photo on macOS. *Use when signs, notes, receipts or interface text are difficult to read from one frame.*
- **yt** — find an answer in an accessible online video using captions, timed transcripts and selected frames. *Use for a YouTube tutorial, talk or demo when the user needs notes, a timestamp or a visual detail.*

### Where the code lives

The game's Luau code and instances live in the **Roblox cloud experience** and are edited through Studio MCP (`roblox-studio-workflow`) — they are **not stored in Git**. Git / the tracker holds only **planning artifacts**: `ROADMAP.md`, PRDs, slices, and UI design briefs. Never commit game code here, and never treat a Git checkout as the source of truth for the place — the cloud experience is.

### Project config

- **Tracker:** see `docs/agents/tracker.md`.
- **Triage labels:** see `docs/agents/triage-labels.md`.
- **UI design artifacts:** see `docs/agents/design.md`.
- **Roadmap index:** `ROADMAP.md` — `[ ]` not started · `[~]` built & tested, awaiting approval · `[x]` built, playtested, and approved.
