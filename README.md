# VCode Studio

VCode Studio is a mobile-first workspace prototype for a code-driven video editor.

## Current milestone: V1.2

The single-file HTML application now includes:
- Project Explorer with a sample project tree
- Video preview surface and simulated playhead
- Timeline with selectable tracks
- Expandable Layer Inspector: Transform, Animation, Effects
- Basic layer creation and deletion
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

This remains a UI and project-data prototype, not a video rendering engine. Playback moves a simulated playhead; it does not decode or render imported media. The custom video scripting language, parser, renderer, asset pipeline, and export-to-video system are future milestones.

## Design decisions

- File Explorer and Timeline are both present.
- Layer editing uses a split visual/code approach.
- Layer Inspector has Transform, Animation, and Effects sections.
- Shared effect instances are configured centrally through UsedTools; layer-level Effects are informational.
- Layer number controls stacking order, not media type.
- Stable layer IDs are separate from visible names and ordering.
