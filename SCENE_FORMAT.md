# Scene plan format for Claude

Claude should produce one JSON file per video. Do not put the user's MP3 into the JSON or upload it to GitHub. The user selects the MP3 privately in the browser studio.

```json
{
  "title": "The Town Where Everyone Could Fly",
  "format": { "width": 720, "height": 1280, "fps": 30 },
  "scenes": [
    {
      "id": "scene_01",
      "start": 0,
      "end": 4.2,
      "location": "town",
      "background": "#82b8e8",
      "camera": "push",
      "caption": "EVERYONE COULD FLY",
      "actors": [
        { "id": "hero", "name": "Hero", "color": "#2785d8", "skin": "#e8b995", "pants": "#263b68", "position": [0,0,0], "action": "run", "emotion": "shocked" }
      ],
      "sfx": []
    }
  ]
}
```

## Required rules
- Output valid JSON only when the user asks for a scene plan.
- `scenes` must be ordered by `start`; `start` and `end` are seconds on the MP3 timeline. The first scene starts at 0 and the last scene ends at the narration duration.
- Use 0.8–2.5 second shots for fast story shorts; use longer shots only for a clear dramatic beat.
- Use a scene for each distinct visual beat. Avoid changing location for every sentence if the same set can be reused.
- Use `location`: `town` or `school` (unknown values fall back to town).
- Use `camera`: `push`, `orbit`, `crash`, `track`, or `static`.
- `caption` is optional and should be short, uppercase, and readable.
- Actor `position` is `[x,y,z]`; keep x between -3 and 3, y around 0, z between -2 and 2.
- Supported `action` values: `idle`, `walk`, `run`, `jump`, `fall`, `dance`, `laugh`, `cry`, `panic`, `point`, `wave`, `cheer`, `shrug`, `think`, `recoil`, `sit`, `fly`, `spin`, `talk`, `surprised`.
- Keep recurring character IDs, colors, skin and pants consistent across scenes.
- Avoid more than 4 foreground actors in one scene for iPad performance.
- Include exact scene timings. If exact word timestamps are not available, use narration transcript and duration to estimate; tell the user timing is approximate. Never claim phoneme-perfect lip sync.
- The current browser renderer animates stylized procedural block-toy characters and simple town/school environments. Do not promise imported custom 3D models, photorealistic rendering, advanced cloth/physics, or full facial lip-sync in this version.

The complete list of procedural actions, camera moves and environments is also recorded in `packs/animation-library.json`.

## Optional sound-effect cues

Add an `sfx` array to a scene. `time` is seconds after that scene starts. The file must exist in `sfx/` and be a WAV filename from the included pack.

```json
"sfx": [
  { "time": 0.8, "file": "whoosh.wav", "gain": 0.65 },
  { "time": 1.4, "file": "bonk.wav", "gain": 0.9 }
]
```

The browser renderer preloads referenced WAV files and mixes them into the recorded audio stream when recording. SFX cues are currently mixed during export; preview playback is for visual timing and narration review.
