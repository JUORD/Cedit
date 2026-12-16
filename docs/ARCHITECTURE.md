# VCode Studio — Architecture Notes

## Product direction

A code-driven video editing environment with a visual workspace. The visual workflow is inspired by the clarity of mobile motion-design editors, while project data and execution remain independent.

## V1.1 workspace

1. Project Explorer
2. Video Preview
3. Timeline
4. Layer Inspector
5. Code Editor surface

The mobile layout exposes these areas as navigable panels. Desktop/tablet layouts arrange them in a multi-panel workspace.

## Unified project state

The prototype keeps layer data in one JavaScript project object. Inspector controls, preview transforms, and timeline rows read from that object. This is the foundation for later file serialization and parser synchronization.

## Layer model

Each layer has:
- Stable `id`
- Display name
- Type (Text, Shape, Audio, etc.)
- Transform values
- Timeline start and duration
- Keyframe collection

The layer index determines stacking order. The media type is independent of its index.

## Shared tools

Tool definitions live under `Tools/`. Instances and shared settings live in `UsedTools`. A layer may consume a shared effect instance, but the instance settings are edited centrally rather than overridden by the layer.

## Planned milestones

- V1.2: project file model, import/export project data, robust file explorer
- V1.3: layer model and ordering rules
- V1.4: editable timeline and keyframe interpolation
- V1.5: tool definitions, groups, and UsedTools references
- V1.6: language grammar, parser, diagnostics, and two-way code/state synchronization
- Later: media decoding, rendering pipeline, audio engine, and export

## Current limitations

The current prototype does not render or export video. Playback advances a simulated playhead. The code editor is a basic text surface, not a full language-aware editor. Some sample project files are represented as in-app examples and are not yet persisted as separate files.
