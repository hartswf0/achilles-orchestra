# ORCA x RIPPLES x SHIELDS

## 1. Non-Toy Application

The current floor should be treated as three cooperating layers, not one blended demo:

1. `rcc-eco` remains the authoritative field engine.
   It owns node selection, topology, timeline, branch memory, right-click and long-press operations, packets, and visible propagation.

2. `preview (12)` remains the authoritative worldtext engine.
   It owns ecology, scenario friction, modifier-aware synthesis, and the idea that every event commits a readable state back into the field.

3. The Achilles shield becomes a per-node execution surface.
   It is not a fullscreen replacement for the field. It is the local shield state of one node.

The mistake to avoid is turning the shield into a decorative viewer. The shield must be a durable local state carrier for each node, and its contents must be produced from real field packets and written back into the field.

## 2. Architectural Reframe

Every grid node becomes a compound object:

```ts
type FieldNode = {
  id: string;
  coord: [number, number];
  entity: string;
  tag: "DEFAULT" | "GOAL" | "OBSTACLE" | "SHIFT";
  packetHistory: PacketEvent[];
  worldtextState: WorldtextState;
  shieldState: ShieldState;
  sequencerState: SequencerState;
  audioFeedbackState: AudioFeedbackState;
};
```

The key addition is `shieldState`.

```ts
type ShieldState = {
  core: string;
  inner: string[];
  middle: string[];
  outer: string[];
  rim: string[];
  activePromptTags: string[];
  compiledPrompt: string;
  differentialVariants: ShieldVariant[];
  stampedVariantId: string | null;
  lastRenderAt: number;
};
```

This means each node has its own Achilles surface:

- `core`: current operator premise
- `inner`: immediate fragments
- `middle`: worldtext commitments
- `outer`: active prompt tags and constraints
- `rim`: sequencer and routing residues

The shield is therefore not a separate mode. It is the local memory geometry of a node.

## 3. Existing File Responsibilities

Use the current stack this way:

### `/Users/gaia/TRAIN YARD/PROCESS/rcc-eco.html`

Keep and extend:

- node grid
- packet routing
- branch tree
- timeline cursor
- context menu
- minimap
- event typing

Add:

- `shieldState` on every node
- shield update on every packet commit
- per-node bridge status for sequencer/audio

### `/Users/gaia/TRAIN YARD/PROCESS/preview (12).html`

Keep and extend:

- scenario selection
- ecology friction
- modifier set
- worldtext synthesis grammar

Add:

- output must fill `shieldState.middle`
- extracted prompt tags must fill `shieldState.outer`
- worldtext synthesis must return operator-facing deltas, not only prose

### `/Users/gaia/TRAIN YARD/cme-002.html`

This should become the integration sandbox:

- keep node-first forge behavior
- upgrade forge from prompt panel to actual shield panel
- add bridge payload inspection
- make variant stamping mutate `shieldState`, not just UI

## 4. The Real Data Loop

The non-toy loop is:

```text
STONE / CHAT / CONTEXT ACTION
  -> packet created in field
  -> packet propagates through mesh
  -> node worldtext synthesis commits local interpretation
  -> shield state updates
  -> sequencer bridge derives operator injections
  -> audio engine executes
  -> audio metrics write back into field physics
  -> next packet routes under changed conditions
```

The point is that the audio side is not a visualization target. It becomes a write-back system that modifies routing, friction, and node behavior.

## 5. Mapping Shield Rings to Engine Responsibilities

Use the Achilles ring logic as a strict local data structure:

### Core Ring

What entered the node most recently.

- latest stone
- selected chat message
- current operator premise

This is the field-to-shield ingress point.

### Inner Ring

Immediate fragment generation.

- short semantic fragments
- local packet deltas
- collision notices

This is where `preview (12)` style worldtext fragments should land first.

### Middle Ring

Stable worldtext commitments.

- current node worldtext
- therefore lines
- retained descriptions

This is the canonical readable state of the node.

### Outer Ring

Compilation constraints.

- chat tags
- scenario modifiers
- node tag
- active style wrapper
- filter and aesthetic switches

This ring determines how the shield emits prompt variants.

### Rim

Bridge and sequencer residues.

- outgoing spawn targets
- Orca operator injections
- last audio feedback
- last topology rewrite

This is where the node touches the larger machine.

## 6. ORCA Integration That Is Not Toy-Level

Do not treat Orca as a cute parallel animation. Treat it as a downstream operational lattice driven by node updates.

Each node emits a compact bridge frame:

```ts
type BridgeFrame = {
  nodeId: string;
  coord: [number, number];
  packetId: string;
  tag: "DEFAULT" | "GOAL" | "OBSTACLE" | "SHIFT";
  pressure: number;
  momentum: number;
  friction: number;
  compiledPromptTags: string[];
  operatorInjection: OperatorInjection[];
  timestampMs: number;
};
```

The crucial field is `operatorInjection`.

```ts
type OperatorInjection = {
  type: "WRITE" | "MOVE" | "BANG" | "ERASE" | "SHIFT";
  targetCell: [number, number];
  glyph: string;
  value: string | number | null;
  ttl: number;
  reason: string;
};
```

This lets a node emit actual sequencer changes instead of vibe.

Examples:

- `GOAL` packet with high momentum writes pitch or harmonic operators ahead of direction of travel
- `OBSTACLE` packet emits `*` bangs and noise/distortion operators at collision points
- `SHIFT` packet rewrites neighboring cell operators or teleports them
- `DEFAULT` packet reinforces rhythmic or textual continuity

## 7. Audio Write-Back Must Affect Field Physics

Without write-back, this stays shallow.

Add an audio feedback frame:

```ts
type AudioFeedbackFrame = {
  nodeId: string;
  rms: number;
  centroid: number;
  entropy: number;
  transientCount: number;
  dominantBand: "low" | "mid" | "high";
  timestampMs: number;
};
```

Map it back into field state:

- `rms` raises local pressure
- low `centroid` increases friction
- high `centroid` decreases friction and increases routing volatility
- high `entropy` mutates active prompt tags or reroute weights
- transient spikes trigger branch creation or collision events

This turns audio into a physical participant rather than a passive output.

## 8. Required New State Objects

To implement this through existing infrastructure, add these objects directly instead of hiding them in UI code:

```ts
type PacketEvent = {
  id: string;
  type: "stone" | "fragment" | "worldtext" | "therefore" | "spawn" | "stamp" | "audio_feedback";
  text: string;
  fromNodeId?: string;
  toNodeId?: string;
  tags: string[];
  time: number;
};

type WorldtextState = {
  latest: string;
  fragments: string[];
  therefore: string;
  sourceTags: string[];
  sourcePacketId: string | null;
};

type SequencerState = {
  activeCells: Record<string, string>;
  pendingInjections: OperatorInjection[];
  lastBridgeFrame: BridgeFrame | null;
};

type AudioFeedbackState = {
  lastFrame: AudioFeedbackFrame | null;
  accumulatedPressureDelta: number;
  accumulatedFrictionDelta: number;
};
```

## 9. Exact Payloads

### Mesh Tick Output

```json
{
  "type": "mesh_tick",
  "nodeId": "N_4_4",
  "coord": [4, 4],
  "packetId": "P_102",
  "tag": "SHIFT",
  "pressure": 0.62,
  "momentum": 0.48,
  "friction": 0.31,
  "worldtext": "The archive surface gives way and reroutes the premise into a neighboring conduit.",
  "promptTags": ["archive", "reroute", "conduit"],
  "spawnTargets": ["N_5_4", "N_4_5"],
  "timestampMs": 1741824000000
}
```

### Shield Update

```json
{
  "type": "shield_update",
  "nodeId": "N_4_4",
  "core": "latest stone: SHIFT THE ARCHIVE",
  "inner": [
    "collision detected at local seam",
    "prompt tags bias toward reroute"
  ],
  "middle": [
    "The archive surface gives way and reroutes the premise into a neighboring conduit.",
    "Therefore, this node no longer acts as a passive shelf."
  ],
  "outer": [
    "#archive",
    "#reroute",
    "#conduit",
    "SHIFT",
    "ATTIC",
    "Dust",
    "Shadows"
  ],
  "rim": [
    "spawn->N_5_4",
    "spawn->N_4_5",
    "orca:WRITE",
    "audio:rms+0.12"
  ],
  "compiledPrompt": "Museum archive photography of a local archive rupture node..."
}
```

### Orca Injection

```json
{
  "type": "orca_injection",
  "sourceNodeId": "N_4_4",
  "packetId": "P_102",
  "ops": [
    {
      "type": "WRITE",
      "targetCell": [12, 7],
      "glyph": "D",
      "value": 3,
      "ttl": 4,
      "reason": "SHIFT packet momentum converted into delay offset"
    },
    {
      "type": "BANG",
      "targetCell": [13, 7],
      "glyph": "*",
      "value": null,
      "ttl": 1,
      "reason": "collision transient"
    }
  ],
  "timestampMs": 1741824000044
}
```

### Audio Feedback

```json
{
  "type": "audio_feedback",
  "nodeId": "N_4_4",
  "rms": 0.73,
  "centroid": 0.81,
  "entropy": 0.66,
  "transientCount": 3,
  "dominantBand": "high",
  "timestampMs": 1741824000211
}
```

## 10. Infrastructure Split

Do not keep this as one HTML monolith if it is meant to survive.

Split implementation into:

1. `field-engine`
   owns nodes, packets, branches, timeline, context actions

2. `worldtext-engine`
   owns scenario, synthesis, prompt tag extraction, shield text updates

3. `shield-engine`
   owns ring state, variant compilation, stamping, shield rendering

4. `sequencer-bridge`
   owns Orca operator mapping and UDP transport

5. `audio-feedback`
   owns analyzer frames and write-back deltas

The UI layer should only inspect and operate these modules.

## 11. Order of Build

Build in this order:

1. Add `shieldState` to each node in the current grid engine.
2. Make every stone and spawn update the node shield.
3. Make the forge panel render the actual shield rings, not just text blocks.
4. Generate imagetext variants from `shieldState.compiledPrompt`.
5. Add `BridgeFrame` emission per node update.
6. Add Orca operator injection from bridge frames.
7. Add audio feedback frames and write-back into pressure, friction, and branch routing.

If you skip directly to Orca visuals or shield cosmetics, the result will remain shallow.

## 12. Immediate Change To Make In `cme-002`

The next concrete code change should be:

- replace the right-side forge body with a real shield renderer
- bind the five shield rings to node state
- make stamps modify the shield, not only record a chosen variant
- add a bridge inspector tab showing emitted `BridgeFrame` and `OperatorInjection[]`

That is the first non-toy step.
