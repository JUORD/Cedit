# VCode Studio

VCode Studio is a mobile-first workspace prototype for a code-driven video editor.

## Current focus: basic editing (first pass)

The single-file HTML application now includes:
- Project Explorer with a sample project tree
- Video preview surface and simulated playhead
- Timeline with selectable tracks
- Focused Layer Inspector: Caption and Transform/Zoom
- Basic layer creation and deletion\n- Split a selected timeline layer at the playhead into two clips\n- Per-layer zoom/scale control through Transform\n- Caption text creation and editing on text layers
- Keyframe marker data
- Basic code view for project/tool/layer text
- Local project persistence and startup restore through browser storage
- Versioned JSON project export and import with structural validation
- Automatic local save after supported edits
- Undo/redo snapshots

## Run

Open index.html in a modern browser. No build step or package installation is required.

## Project persistence

Use **Save** to store the current project in this browser's local storage. Use **Export JSON** to create a portable .vcode.json backup, and **Import** to restore a previously exported project.

Imported projects must use the supported format identifier vcode-studio-project and schema version 1.

## Important scope note

This remains a UI and project-data prototype, not a video rendering engine. Cut currently splits a layer's timeline range at the playhead; it does not physically edit a source video file. Zoom changes the selected layer's preview scale. Captions are editable text-layer content. Playback moves a simulated playhead; it does not decode or render imported media. Animation, effects, transitions, and the custom video scripting language, parser, renderer, asset pipeline, and export-to-video system are intentionally out of scope for this first editing pass.

## Design decisions

- File Explorer and Timeline are both present.
- Layer editing uses a split visual/code approach.
- Layer Inspector has Transform, Animation, and Effects sections.
- Shared effect instances are configured centrally through UsedTools; layer-level Effects are informational.
- Layer number controls stacking order, not media type.
- Stable layer IDs are separate from visible names and ordering.
