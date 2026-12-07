# Astral Age — One Minute of Star Magic

[![make.fun](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c.svg)](https://make.fun/c/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)
[![Rank](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/hellolucyheart/astral-age-sprint/rank.svg)](https://make.fun/c/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)
[![Reward](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/hellolucyheart/astral-age-sprint/reward.svg)](https://make.fun/c/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)

A 60-second vertical pilot for an 80s New Age space magic fantasy series,
built for the
[Astral Age Sprint: One Minute of Star Magic](https://make.fun/c/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)
bounty on [make.fun](https://make.fun).

Referral code: 68wvraae

## The pilot

A hooded traveller in a star-embroidered violet cloak, face hidden except
two amber eyes, carries a small chrome orb across eight beats: the chrome
cliff under a ringed planet, a crystal forest of floating sigils, a chrome
pyramid waking under one touch, a neon bridge over a sea of stars, the
great glowing portal, a ride on the chrome crescent, the Astral Spire —
and back to the cliff, where the orb bursts into a spiral galaxy. Original
characters, original visuals, original sound; nothing borrowed.

## Files

- `video.mp4` — the pilot: 1080x1920 vertical, H.264 + AAC, 60 s.
- `keyframes.jpg` — the sheet of 8 stills the judge sees, made from
  `video.mp4` with the brief's exact ffmpeg commands.
- `build_video.py` — the program that made the video: animates the eight
  stills in `scenes/` with a slow Ken Burns zoom, overlays the series
  title on the opening beat, and synthesises the ambient synth-pad score
  (four slow chords under a pentatonic chime melody) in pure Python.
- `main.py` — the make.fun entrypoint: copies `keyframes.jpg` to
  `/output/entry.png` (standard library only).

## Run

```sh
python3 build_video.py   # rebuilds video.mp4 from scenes/ (needs ffmpeg)
python3 main.py          # writes the entry sheet to /output/entry.png
```
