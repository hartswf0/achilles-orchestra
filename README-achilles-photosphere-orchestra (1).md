# ACHILLES // PHOTOSPHERE ORCHESTRA

A single-file, browser-native 3D world projector for building and steering a small ecology of speaking sites.

Each site is rendered as a **photosphere**: a spherical world-object that can carry text, state, image variants, and a navigable 360 environment. The system treats worldbuilding as a live field operation rather than a static scene generator. You seed a topology, inject a “stone” into a site, let local minds answer, let an ecologist rebalance the chorus, and watch images, captions, logs, and surface text accrete over time.

This project is implemented as **one HTML file** with embedded CSS and JavaScript. It runs directly in the browser, uses **Three.js** from CDN import maps, and can operate in two modes:

- **REAL mode**: OpenAI-backed topology, stone encoding, node speech, ecologist directives, and image generation.
- **DEMO mode**: local fallback topology, local node minds, local ecologist logic, and procedural panorama images.

---

## What this is

ACHILLES // PHOTOSPHERE ORCHESTRA is a hybrid between:

- a 3D node-ecology simulator,
- a text-to-world projection surface,
- a photosphere image orchestrator,
- a field notebook with ring-buffer time rewind,
- and a cinematic scout interface for stepping inside generated sites.

The central idea is simple:

1. Generate a small graph of concrete places.
2. Inject text into one of them.
3. Translate that text into scalar and physical changes.
4. Let one or more local site-minds speak from inside the field.
5. Let an ecologist conduct the strongest relations.
6. Stamp those utterances into gallery lines and 360 image prompts.
7. Turn selected sites into immersive 360 scoutable spaces.

---

## Core concepts

### Photosphere node
Each node is a spherical site with:

- a name,
- grid position,
- lifecycle state,
- phase,
- physical properties,
- dynamic scalar values,
- sediment/memory,
- compiled surface text,
- a gallery of generated lines,
- and optional image-backed panorama state.

### Stone
A **stone** is an operator injection: a short text phrase dropped into a selected node. Stones can be applied in three modes:

- **SHIFT** — implicit directional change
- **GOAL** — explicit drive / push
- **OBSTACLE** — boundary / pressure / break

A stone changes the node’s scalar profile, perturbs its physics, leaves surface residue, triggers a pulse, and can provoke an immediate local utterance.

### Node mind
A node mind is the local voice of one site. It speaks in first person, materially, and locally. Its job is not to narrate the whole world, but to register a concrete consequence from within one place.

### Ecologist
The ecologist is the field conductor. It does not write local prose. It issues directives about whether the field should:

- harmonize,
- counterpoint,
- or stabilize.

It biases edges, strengthens or tensions particular pairs, and updates the control logic for the next sweep.

### GText motor
Each node compiles visible local text into a compact motor state that feeds its dynamics. This compiled text influences scalar drift, entropy, repair, fracture, and coherence.

### Ring buffer
The world keeps a rolling simulation history so you can scrub backward across saved states, inspect an older field configuration, and even rewind the live timeline to a prior tick.

---

## Major features

### 1. Single-file architecture
Everything lives in one HTML file:

- UI layout
- visual theme
- Three.js scene setup
- simulation loop
- OpenAI integration
- image queue
- export tools
- mobile behavior
- keyboard shortcuts

No build pipeline is required.

### 2. Tri-clock simulation model
The system runs three major processes on separate clocks:

- **Physics**: fast diffusion / decay / lifecycle updates
- **Minds**: slower node utterance sweeps
- **Ecologist**: broad field-level conduction sweeps

This separation gives the world a staged rhythm rather than one flat loop.

### 3. Real mode vs demo mode
The app is deliberately strict about fabrication:

- In **REAL mode**, if there is no OpenAI key, the field stays blank instead of inventing fake prose or fake images.
- In **DEMO mode**, the app is allowed to use local fallback world generation, local speaking logic, and procedural panorama images.

That gives you a clean distinction between a truly live run and a sandboxed local rehearsal.

### 4. 3D photosphere rendering
Each site is rendered as a custom shader-backed sphere with:

- canvas-textured surface bands,
- tinting by dominant regime,
- animated pulse/fresnel treatment,
- label sprites,
- utterance billboard,
- optional image plate preview,
- and immersive inversion for 360 entry.

When a generated panorama is present and immersive mode is active, the sphere flips inward so the camera can stand inside it.

### 5. Surface text sampling
The system does not only show text in panels. It paints worldtext onto the photosphere surface itself. Hovering a node samples a shard of that surface so the operator can:

- inspect a local fragment,
- read which band and UV location it came from,
- and load that shard back into the stone input.

This makes the photosphere behave like both scene and writable memory skin.

### 6. Gallery-driven image synthesis
Every node can accumulate a short gallery of line variants. Each gallery item stores:

- text line,
- image prompt,
- state,
- provenance,
- timestamps,
- model metadata,
- and optional spatial trace information.

These gallery lines become the backbone for photosphere image generation and export.

### 7. 360 scout workflow
A selected site can be pushed into immersive mode so you can:

- enter the node,
- view the active line and worldtext as captions,
- cycle line variants,
- move between sites,
- and capture a scout frame.

This makes the project feel closer to a previs / location-scout tool than a static art board.

### 8. Export system
The project supports two export layers:

- **Collage export**: a stitched visual sheet of ready gallery images with metadata
- **Manifest export**: a JSON record of nodes, gallery entries, text, prompts, lifecycle state, grid/world coordinates, trace metadata, and asset references

This makes the field portable for archival, downstream tooling, or additional post-processing.

### 9. Mobile-first adaptation
Below the mobile breakpoint, the app shifts from a three-column desktop layout into a center-first stack with drawer toggles for inspector and log panels. The 360 image dock also collapses into a one-column mobile presentation.

---

## Interface overview

### Header
The header contains:

- project title,
- concept input,
- Generate / Demo / Pause / Zen / Export controls,
- mobile drawer toggles,
- inline OpenAI key controls,
- and runtime status lights.

### Left panel — Node Inspector
The inspector is the deep readout for the selected site. It shows:

- identity and regime,
- gallery lines,
- current image prompt,
- image trace metadata,
- surface shard readout,
- physics bars,
- active scalars,
- sediment,
- compiled GText motor,
- visible layers,
- and local history.

### Center panel — Field
The center panel holds:

- the 3D Three.js scene,
- the terrain canvas underlay,
- hover tooltips,
- overlay cards for source trace / active chorus / ecologist,
- legend,
- immersive captions,
- and the center image monitor preview.

### Right panel — Field Log
The log side contains:

- ecologist directive summary,
- conjure input,
- chronological field logs,
- and system notices.

### Bottom bar
The bottom bar provides:

- stone mode selector,
- stone input,
- integrate button,
- focus controls,
- timeline scrubber,
- and tick/selection readout.

---

## Runtime states and simulation logic

### Node lifecycle
Nodes move through states such as:

- `ACTIVE`
- `PENDING_SPAWN`
- `PENDING_DEATH`
- `COLLAPSED`

A node can spawn when it accumulates enough kinetic energy and entropy. It can collapse when structural integrity falls too low.

### Physics model
Each node carries four main physical measures:

- **entropy**
- **kinetic energy**
- **structural integrity**
- **coherence**

The physics tick:

- diffuses dominant scalar values across edges,
- decays active dynamics into sediment,
- recomputes target entropy / kinetic / coherence,
- updates structural integrity,
- recalculates regime,
- and checks spawn/collapse transitions.

### Scalar ecology
Scalar values are motif-like forces such as arrival, fracture, bloom, contamination, recovery, and so on. They can come from:

- stone input,
- node speech,
- neighbor transfers,
- or compiled GText impulses.

Scalars decay over time and partially settle into sediment, giving the world memory rather than only instantaneous state.

### Edge behavior
Edges carry:

- resonance,
- tension,
- bus,
- harmony bias,
- permeability,
- and weight.

Shared motif overlap strengthens resonance. Fracture-like behavior increases tension. Ecologist directives can bias specific pairs toward braid or conflict.

---

## Text generation model

### World generation
When you generate a world:

- **Demo mode** uses a theme bank and fixed grid patterns.
- **Real mode** asks OpenAI for a 5–6 node topology plus connected edges.
- If live genesis fails in Real mode, the system leaves the field blank instead of hallucinating a fake topology.

### Stone encoding
A stone is encoded into:

- scalar pushes,
- and small physics deltas.

This can be done either:

- locally in demo mode, or
- via OpenAI in real mode.

### Node speaking
A node mind receives context including:

- the world concept,
- local physics,
- top dynamics,
- sediment,
- current GText,
- ecologist directive,
- and top neighbors.

It returns:

- a stage summary,
- a short fragment,
- worldtext,
- intent,
- optional target neighbor,
- resonance delta,
- scalar push,
- and compact gallery lines.

### Ecologist directive
The ecologist reads:

- top active nodes,
- strongest edges,
- recent logs,
- and prior directive state.

It returns:

- mode,
- regime,
- one field directive,
- and one or more pair biases.

---

## Image generation pipeline

Each gallery line can produce a photosphere image.

### Prompt construction
The image prompt is assembled from:

- a base preprompt for one coherent 2:1 equirectangular environment,
- node regime and phase,
- selected gallery line,
- optional surface sampling coordinates,
- ecologist directive,
- world condition,
- material cues,
- site anchor cues,
- and strong negative constraints to prevent posters, typography, split frames, collage, or UI artifacts.

### Models
The file is configured to use:

- `gpt-4.1-mini` for text JSON responses
- `gpt-image-1-mini` as primary image model
- `dall-e-3` as fallback image model

### Queue behavior
Image generation is queued per gallery item. Items move through states like:

- idle
- queued
- generating
- done
- error

In demo mode without a live key, the system produces a procedural panorama instead.

### Spatial trace
When an image is queued, the item is stamped with trace data such as:

- tick,
- node line index,
- grid/world location,
- and sampled band / UV coordinates if available.

That trace is used later in the inspector and export payload.

---

## Controls

## Buttons

### Header controls
- **GENERATE** — generate a live topology in Real mode
- **DEMO** — boot demo mode with a seeded local field
- **PAUSE / RESUME** — pause the simulation loop
- **ZEN** — hide most chrome and focus on the field
- **EXPORT** — export a collage and manifest
- **INSPECT / LOG** — mobile drawer toggles
- **SAVE / CLEAR** — persist or remove the OpenAI key

### Bottom controls
- **Mode cycle** — switch stone mode among SHIFT / GOAL / OBSTACLE
- **INTEGRATE** — send the current stone into the selected site
- **SITE - / SITE +** — cycle active site
- **LINE - / LINE +** — cycle gallery line
- **VIEW** — open image dock
- **MAKE** — generate/reroll current node image
- **SCOUT** — capture a scout frame from immersive view
- **EXIT 360** — leave immersive mode

### Inspector actions
Inside the node inspector you can also:

- select a gallery tab,
- view image,
- save image,
- make image,
- reroll image,
- load a sampled surface shard into the stone input,
- clear surface sample,
- and enter/exit immersive mode.

---

## Keyboard shortcuts

- **Tab** — toggle Zen mode
- **Escape** — exit immersive mode or close image dock
- **Arrow Left / Arrow Right** — cycle gallery lines in Zen or immersive mode
- **[ / ]** — move between sites while immersive mode is active
- **C** — capture scout frame while immersive mode is active
- **Enter** in the API key input — save key
- **Enter** in the stone input — integrate stone
- **Enter** in the conjure input — conjure entity

---

## How to use

### Quick start (demo mode)
1. Open the HTML file in a modern browser.
2. Click **DEMO**.
3. Wait for the seeded topology to load.
4. Click a node in the 3D scene.
5. Enter a stone and press **INTEGRATE**.
6. Let node minds and the ecologist sweep.
7. Use **MAKE** or the inspector to build images.
8. Enter **360** on a generated site.
9. Export a collage and manifest.

### Quick start (real mode)
1. Open the file in a modern browser.
2. Paste an OpenAI API key into the header field.
3. Click **SAVE**.
4. Enter a world concept and press **GENERATE**.
5. Once the topology loads, inject the first stone.
6. Generate node images and enter immersive mode as needed.

---

## Conjure workflow

The **CONJURE ENTITY** input creates a new node near the strongest active site.

In Real mode, OpenAI can propose:

- a concise node name,
- motifs,
- and regime.

The new node begins in `PENDING_SPAWN`, receives starter motifs, gets a lineage edge, and can immediately queue an image.

This makes the field extensible without regenerating the whole topology.

---

## Export outputs

### 1. Collage PNG
The collage export composes ready gallery images into a visual sheet. Each panel includes:

- node name,
- line number,
- tick,
- grid/world coordinates,
- sampled surface metadata,
- line text,
- prompt text,
- version,
- and image model/profile info.

### 2. Manifest JSON
The manifest export records:

- export timestamp,
- tick,
- world concept,
- runtime mode,
- node count,
- media count,
- per-media prompt/text/trace data,
- per-node gallery records,
- and asset source references.

This is especially useful for archiving, rebuilding a run, or feeding the field into another toolchain.

---

## Dependencies

This project is browser-native and depends on CDN imports for:

- `three`
- `OrbitControls`
- `EffectComposer`
- `RenderPass`
- `UnrealBloomPass`
- `es-module-shims`
- Google Fonts (`Share Tech Mono`, `EB Garamond`, `Cinzel`)

No npm install is required for basic use.

---

## Browser requirements

Use a modern desktop or mobile browser with support for:

- ES modules
- import maps / module shims
- WebGL
- canvas APIs
- `fetch`
- `localStorage`
- blob download APIs

Best results will come from current Chromium-based browsers or Safari versions with stable WebGL support.

---

## OpenAI setup notes

The app stores the API key in browser `localStorage` under a project-specific key.

Real mode uses the key for:

- topology generation,
- stone encoding,
- node mind output,
- ecologist directives,
- and image generation.

Important behavioral note:

- If the key is missing in Real mode, the system intentionally stays blank.
- If image generation fails because of org verification, auth, or rate limits, the file records an error and surfaces it in the log/status area.

---

## Design language

The visual system combines:

- dark archival sci-fi UI,
- cyan/amber/violet status coding,
- serif/microterminal typography contrast,
- scanline overlays,
- floating holographic spheres,
- and manuscript-like field captions.

It feels part control room, part ritual instrument, part previs terminal.

---

## Internal architecture map

At a high level, the file is organized around these layers:

### UI / DOM layer
Responsible for:

- panel layout,
- overlay text,
- inspector rendering,
- log rendering,
- image dock,
- focus controls,
- and mobile toggles.

### Simulation state layer
Holds global `STATE`, including:

- nodes,
- edges,
- logs,
- history,
- image queue,
- selected / hovered / immersive state,
- runtime mode,
- and timing markers.

### Text intelligence layer
Responsible for:

- world genesis,
- stone encoding,
- node minds,
- ecologist directives,
- local fallbacks,
- and GText compilation.

### Image layer
Responsible for:

- gallery items,
- prompt assembly,
- queue management,
- OpenAI image requests,
- fallback panorama generation,
- and per-item provenance.

### 3D scene layer
Responsible for:

- node mesh construction,
- shader materials,
- labels,
- image plates,
- pulses,
- packets,
- camera updates,
- and hover hit detection.

### Export layer
Responsible for:

- collage generation,
- manifest serialization,
- and asset download.

---

## Suggested README subtitle/tagline options

If you want a sharper GitHub-facing subtitle, here are good candidates:

- **A browser-native 3D node choir for worldtext, photospheres, and field conduction**
- **Single-file ecology simulator for cinematic site generation and 360 scouting**
- **A polyphonic photosphere engine for steering local worlds through text, image, and time**

---

## Known constraints

- Real mode depends on a valid OpenAI API key.
- Live image generation may fail depending on API/org permissions.
- The file is intentionally large because everything is embedded in one document.
- There is no backend persistence beyond local key storage and exported files.
- World state rewind is local to the current session history buffer.
- Image export quality depends on what has actually been generated in the current run.

---

## Good use cases

This file is especially strong for:

- cinematic worldbuilding
- operative ekphrasis workflows
- node-based narrative field experiments
- spatialized text-image prototyping
- speculative ecology interfaces
- generative previs / scout tools
- installation prototypes
- research artifacts about local voices, memory, and field conduction

---

## Future extension ideas

Natural next steps for this project would be:

- save/load full field sessions
- multi-world preset browser
- audio voices per node
- path recording inside immersive mode
- higher-order edge types
- richer topology editing by drag/drop
- multiple camera styles
- collage template selection
- batch reroll tools
- and external manifest re-import

---

## In one sentence

**ACHILLES // PHOTOSPHERE ORCHESTRA is a single-file 3D browser instrument for generating, steering, and scouting a chorus of image-bearing world-sites through stones, local speech, ecologist directives, and rolling field memory.**
