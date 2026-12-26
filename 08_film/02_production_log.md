# Trailer Production Log

Shot numbers match `01_trailer_script.md`. The script has 20 shots that need video.

## Status

| Shot | Status | File | Notes |
|---|---|---|---|
| 2: Colombo coastline | Start frame ready | `start_frames/S02_Colombo_START.jpg` | Slightly pinker than the other shots. Match the colour in the edit. |
| 3: The point of light | **Final** | `clips/S03_Light_FINAL.mp4` | Take 1. The single light splits early, at about 1 second. |
| 4: Adrian at the window | **Final** | `clips/S04_Adrian_FINAL.mp4` | Take 2. |
| 5: The strike | **Final** | `clips/S05_Strike_FINAL.mp4` | Take 1, repaired in the edit: the beam turned into lightning after 1.5 seconds, so it was replaced with the straight beam. Starts from the last frame of Shot 3. |
| 7: Mira in the lab | **Final** | `clips/S07_Mira_FINAL.mp4` | Use about the first 3 seconds, before the glow turns into lightning. |

All other shots: not started.

## Decisions

- **Adrian:** `references/ADRIAN_FINAL.jpg` (ID badge clipped to the jacket).
- **Mira:** `references/MIRA_FINAL.jpg` (white lab coat).
- **Look:** pale overcast sky, cool grey-green tones, dim light. This replaces the clear blue sky in the script.
- **Lab:** modern underground facility, not vintage equipment.

## Settings and credits

Google Flow, Omni Flash, 16:9, 720p, 5 seconds, one output. Each 5-second clip costs 15 credits.

| Date | Clips made | Video credits |
|---|---|---|
| 2026-12-25 | Shot 4 takes 1 and 2, Shot 7 | 45 (estimated from 15 per clip) |
| 2026-12-26 | Shots 3 and 5 | 30 (estimated from 15 per clip) |

## Prompts

### Shot 4, take 2 (final)

> The man watches the sky through the window. Far away in the sky, seen only through the glass, one tiny cold white point of light slowly becomes slightly brighter. It stays small, distant and still, and never passes in front of the window frame. No sunburst, no lens flare, no golden light. Room lighting stays dim and cool. A faint white glint appears on his glasses. He blinks once, his brow tightens and he holds his breath. Very slow, slight push in, ending at head and shoulders. His face, glasses and clothing stay unchanged. Low ambient hum, no dialogue, no music. Photorealistic, cinematic.

### Shot 2 (next)

> Slow, smooth aerial drone move forward along the coastline toward the city. Gentle waves roll onto the beach, tiny cars move along the road, palm trees sway slightly. Buildings and skyline stay solid and unchanged. Calm, ordinary morning. Natural ocean and wind sounds, no music, no voices. Photorealistic, cinematic.

### Shot 3 (final)

> Locked-off static camera. Waves move gently. High in the centre of the empty sky, a tiny cold white point of light silently appears. It stays perfectly still and slowly grows brighter, then separates into three small identical points in a row. No sunburst, no lens flare, no smoke trails, no aircraft. The sky and sea stay cool grey. Quiet waves with a low rising hum, no music. Photorealistic, unsettling.

### Shot 5 (final)

> Locked-off static camera. Three small cold white lights hang motionless in the sky. For one second the sea is calm. Then a perfectly straight, thin white line instantly cuts across the whole sky from left to right, passing through the three lights, and hangs there motionless. The air around it ripples like heat haze. A moment later, a pressure wave races across the sea toward the camera, flattening the waves and throwing up spray. No fire, no explosion, no lightning. Cool grey tones. Near silence, then one deep, distant boom. Photorealistic.

## File rules

- Names: `S04_Adrian_FINAL.mp4` for approved clips, `S02_Colombo_START.jpg` for start frames.
- Commit approved takes only. Keep rejected takes outside the repo.
- GitHub blocks files over 100 MiB. Keep large exports, such as the finished trailer, outside normal commits.
