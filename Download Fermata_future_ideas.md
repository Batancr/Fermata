# Fermata — Future Ideas Backlog

_Last consolidated: 1 December 2026_

This file is a parking lot for features that have been seriously considered for Fermata but are not treated as shipped. Before implementing an item, verify it against the current `docs/` build and preserve existing user data and working playback/timer behavior.

## 1. Per-video audio intensity / dynamics graph

### Idea
Show a visual timeline for each video that represents how strong or quiet the audio is across the recording. The graph could make it easy to see quiet passages, crescendos, applause, breaks, or high-energy sections at a glance.

### Desired UX
- A compact waveform/envelope underneath the video progress bar or in the track details.
- Horizontal position = video time.
- Vertical height = relative audio level/energy.
- Current playback position overlays the graph.
- Clicking/tapping a position could seek to that point if the player allows it.
- Cache generated analysis by YouTube video ID so it does not need to be recalculated every visit.
- Later refinement: distinguish broad loudness from frequency content, or mark unusually quiet/loud regions.

### Technical reality
Fermata currently plays YouTube through YouTube's embedded player. The YouTube IFrame/API is useful for player control and metadata, but it is not an API for obtaining the decoded PCM audio samples needed to calculate a true waveform or RMS/loudness envelope.

A normal Web Audio API implementation would be:

`audio samples -> AudioContext -> AnalyserNode / offline analysis -> RMS or peak windows -> downsampled points -> Canvas/SVG graph`

However, that requires Fermata to have access to the underlying audio stream. Audio inside a cross-origin YouTube iframe is isolated from the parent page, so the parent app should not assume it can connect that audio to an `AnalyserNode`.

### Candidate architectures
1. **Best fit if the source is directly accessible audio:** Web Audio API in the browser. Analyze small windows (for example, 50-200 ms), calculate RMS/peak values, normalize, heavily downsample, then draw with Canvas. This is lightweight and can be entirely client-side.
2. **Precomputed analysis service:** a permitted external/backend process analyzes audio that it is authorized to access, stores only a small array of amplitude/loudness points keyed to the video, and Fermata downloads that analysis. This avoids real-time browser analysis but adds hosting, processing, cache/versioning, and source-rights concerns.
3. **Metadata/proxy visualization:** if only YouTube metadata/player information is available, do not call it an audio waveform. A synthetic/progress visualization could still be built, but it would not represent genuine audio strength.

### Recommended first prototype
Prototype the renderer independently using a local/owned audio sample before attempting YouTube integration. That proves the graph/UI and data format without disturbing playback. A useful stored shape would be roughly 500-2,000 normalized points for a long video rather than raw samples.

### Status
**Seriously considered, not implemented.**

---

## 2. Lichess live World Championship display

### Idea
Add a dedicated live chess view during major events, originally discussed for the 2026 World Championship.

### Desired UX
- Live board.
- Player names.
- White/Black clocks and visible active clock countdown where reliable timing data permits it.
- Last move highlight.
- Move list.
- Game/match score and game number.
- Link back to Lichess.
- Automatically refresh as broadcast moves arrive.
- Responsive layout that can coexist with Fermata's timer/music experience.

### Proposed source
Use Lichess public broadcast/game data rather than embedding the entire Lichess website. Event/round discovery should be data-driven where possible rather than hard-coded to one URL.

### Status
**Seriously considered, not implemented.**

---

## 3. Schedule / reusable planning blocks

### Idea
Continue developing Fermata's schedule side into a simple visual daily planner connected to focus sessions rather than turning it into a heavy calendar product.

### Desired UX
- Reusable colored schedule blocks.
- Copy one day's plan to another day.
- Quick edit/delete for blocks.
- Low-clutter layout.
- Natural connection between scheduled block, project timer, focus/Pomodoro session and music selection.
- Preserve existing schedule data when the UI evolves.

### Status
**Previously designed/considered. Verify current build before implementing further because parts of scheduling may already exist.**

---

## 4. Deeper project + focus + music integration

### Idea
Make projects, project timers, Pomodoro/focus sessions and music behave as one coherent workflow.

### Examples
- Start a focus session from a project and attribute the time to that project automatically.
- Remember preferred music/playlist for a project or focus mode.
- Let the timer determine or fit the selected music duration where appropriate.
- Keep ordinary play/pause and timer actions simple even when these links exist.

### Status
**Direction seriously considered; verify what is already present before building.**

---

## 5. Sleep timing integration

### Idea
Make sleep timing work coherently with music and timers rather than as an isolated mode.

### Possible behavior
- Music ends/fades with the sleep timer.
- Clear indication of expected finish time.
- Avoid conflict between focus timer, project timer and sleep shutdown behavior.

### Status
**Direction considered; verify current implementation before adding anything.**

---

## 6. Music library/search refinements

### Context
Past work considered a Collections on/off view, flat-library browsing and better searching/sorting. Because several versions were exchanged during troubleshooting, do not assume every proposed version reached production.

### Future-safe ideas
- Search should find items regardless of whether their collection is collapsed.
- Option to view the library without collection grouping while retaining collection definitions.
- Flat-view default can remain order-added, with useful alternatives such as alphabetical and duration ordering.
- Never require destructive migration merely to change library presentation.

### Status
**Some or all may now exist. Treat this as a regression/verification list, not automatically as new work.**

---

## Implementation principles for future work

1. **Current repository is authoritative.** Inspect the live/current `docs/` files before changing anything.
2. **Small changes first.** Do not rewrite the player/library simply to add one visualization or integration.
3. **Preserve local data.** Existing music, collections, projects, schedules and other stored state must survive changes.
4. **Test coordinated files together.** `index.html`, JavaScript modules, the PWA/service worker and cache versions can affect one another.
5. **Test the deployed GitHub Pages build, not only syntax.** Player behavior, cross-origin restrictions, service-worker caches and YouTube behavior require runtime testing.
6. **Never mark an idea as shipped from this document alone.** Move/mark it only after it is present and verified in the deployed build.

## Suggested next experiment

The audio dynamics graph is a good isolated prototype:

1. Add a standalone waveform component using a local/owned test audio file.
2. Compute RMS/peak energy in fixed windows with the Web Audio API.
3. Reduce to a compact normalized array.
4. Render with `<canvas>` and overlay playback position.
5. Test desktop/mobile performance.
6. Only then decide how Fermata can obtain legitimate analyzable audio data for YouTube-backed content.

This separates the **visualization problem**, which is straightforward, from the **YouTube audio-access problem**, which is the real architectural constraint.
