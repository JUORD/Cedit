# VCode Studio

VCode Studio is an early, mobile-first workspace prototype for a code-driven video editor.

## Current milestone: V1.1

The first commit adds a single-file HTML prototype with:
- Project Explorer and sample project files
- Video preview surface
- Layer timeline with selectable tracks
- Expandable Layer Inspector: Transform, Animation, Effects
- Basic layer creation and deletion
- Keyframe markers stored in the in-memory project state
- Code view for project/tool/layer text files
- Local save using browser storage
- Undo/redo snapshots

## Run

Open `index.html` in a modern browser. No build step or package installation is required.

## Important scope note

This is a UI and interaction prototype, not yet a video rendering engine. Playback is a timeline preview simulation; it does not decode or render imported media. The custom video scripting language, parser, renderer, asset pipeline, and export system are future milestones.

## Design decisions

- File Explorer and Timeline are both present.
- Layer editing uses a split visual/code approach.
- Layer Inspector has Transform, Animation, and Effects sections.
- Shared effect instances are configured centrally through `UsedTools`; layer-level Effects are informational.
- Layer number controls stacking order, not media type.
- Stable layer IDs are separate from visible names and ordering.
