# VCode Studio — Architecture Notes

## Product direction

A code-driven video editing environment with a visual workspace. The visual workflow takes cues from mobile motion-design editors, while project data and execution remain independent.

## Current basic editing scope

1. Project Explorer
2. Video Preview
3. Timeline
4. Focused Inspector for caption text and Transform/Zoom
5. Code Editor surface
6. Project import/export controls

## First editing operations

- **Cut:** split the selected layer's timeline interval at the playhead into two adjacent layers, assigning the new segment a fresh ID. Keyframes on the second segment are offset relative to its new start.
- **Zoom:** use the selected layer's Transform scale value to enlarge or reduce it in the preview.
- **Captions:** create a text layer and edit its caption string in the Inspector.

These are project-data and preview operations only. There is no source-video decoder, physical media trim, or final video renderer yet.

## Unified project state

The prototype keeps layer data in one JavaScript project object. Inspector controls, preview transforms, and timeline rows read from that object. Project JSON serializes the project metadata and layer collection.

## Project persistence

- Browser local storage stores the current project on this device.
- Startup attempts to restore the last valid saved project.
- JSON export creates a portable backup.
- JSON import validates the format identifier, schema version, project FPS, duration, layer IDs, and layer names before replacing the active project.
- Current schema: vcode-studio-project, version 1.
- JSON Schema definition: schemas/project-v1.schema.json.

## Layer model

Each layer has:
- Stable id
- Display name
- Type (Text, Shape, Audio, etc.)
- Transform values
- Timeline start and duration
- Keyframe collection

The layer index determines stacking order. The media type is independent of its index.

## Deferred tools

Animation controls, effects, transitions, and additional tool libraries are hidden in this first pass. They will be considered only after cut, zoom, and captions are stable.

## Deferred tools

Animation controls, effects, transitions, and additional tool libraries are hidden in this first pass. They will be considered only after cut, zoom, and captions are stable.

## Shared tools

Tool definitions live under Tools/. Instances and shared settings live in UsedTools. A layer may consume a shared effect instance, but the instance settings are edited centrally rather than overridden by the layer.

## Planned milestones

- V1.3: robust layer model, ordering, rename, duplicate, and layer file persistence
- V1.4: editable timeline and keyframe interpolation
- V1.5: tool definitions, groups, and UsedTools references
- V1.6: language grammar, parser, diagnostics, and two-way code/state synchronization
- Later: media decoding, rendering pipeline, audio engine, and export-to-video

## Current limitations

The current prototype does not render or export video. Playback advances a simulated playhead. The code editor is a basic text surface, not a full language-aware editor. Project Explorer entries for tools and configuration are sample views rather than a complete virtual file system. Local storage is browser/device-specific; use JSON export for backups and transfer.
