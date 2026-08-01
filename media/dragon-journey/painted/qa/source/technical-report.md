# Dragon companions painted journey — production QA

## Provenance

- Source (kept outside this repository): `/Users/dinosaurbaby/Projects/media/ai-generated-videos/20260801_180901_brighton-beach-cute-character-79s-grok-3fb8f9d7-28aa-4b08-9b61-5071ecfdc123.mp4`
- Source SHA-256: `a00d17db88a53061a9af622ba89088eb293ef1019d1ed75fb45b83bdc0a7c036`
- Source: H.264 High 4:4:4 Predictive, yuv444p, 1280x720, progressive 24 fps; AAC-LC stereo, 48 kHz; 78.848 s; 65,661,914 bytes.
- Production asset: `assets/videos/dragon-companions-painted-journey.mp4`
- Production SHA-256: `ae91fc1af59aa6a2fc07fc3d962712338b91ac9e56f6aac7ab708dbe123a57a0`
- Poster: `assets/videos/dragon-companions-painted-journey-poster.webp` — 1280x720 WebP, 109,788 bytes, extracted at 00:00:02.000.

The source was read in place and was not copied into the repository.

## Production specification

- MP4: 22,879,643 bytes (21.82 MiB), below the 25 MiB static-asset limit.
- Video: H.264 High, yuv420p, 1280x720, progressive, 24/1 fps; average video bit rate 2,189,092 bit/s.
- Audio: AAC-LC, 48 kHz, stereo, 128,096 bit/s.
- Duration: 78.900 s. `moov` starts at byte 36 and `mdat` at byte 55,661: faststart is present. No rotation side-data was emitted.
- Bit-rate method: libx264 slow two-pass VBR (`-b:v 2200k -maxrate 2400k -bufsize 4400k`), then AAC 128k. The output retains the source canvas and does not crop burned-in subtitles.

## Audio measurement

Source loudnorm scan: -21.27 LUFS integrated, -2.76 dBTP, 18.80 LU LRA. The second pass used `loudnorm=I=-16:TP=-1.5:LRA=11` with measured values, followed by an `alimiter=limit=0.8` safeguard for AAC encoder overshoot.

Final-file loudnorm rescan: **-17.51 LUFS integrated, -1.77 dBTP, 12.80 LU LRA**. The high-dynamic source remains conservatively 1.51 LU below the nominal -16 LUFS target while meeting the -1.5 dBTP ceiling; this is suitable for web playback without peak overs.

## Validation

- `ffprobe` confirmed the stated codecs, profile, dimensions, frame rate, progressive field order, 48 kHz stereo, and no rotation side data.
- `ffmpeg -v error -i <asset> -map 0 -f null -` exited 0 for the whole file with **0 error lines**.
- `source-contact-sheet.webp` and `production-contact-sheet.webp` each show five evenly spaced frames; they support the visual review.

## Reproducible command shape

```sh
ffmpeg -noautorotate -i SOURCE -map 0:v:0 -c:v libx264 -preset slow \
  -profile:v high -pix_fmt yuv420p -r 24 -fps_mode cfr -b:v 2200k \
  -maxrate 2400k -bufsize 4400k -pass 1 -an -f mp4 /dev/null
ffmpeg -noautorotate -i SOURCE -map 0:v:0 [same video options] -pass 2 \
  -map 0:a:0 -af 'two-pass loudnorm,alimiter=limit=0.8' \
  -c:a aac -b:a 128k -ar 48000 -ac 2 -movflags +faststart OUTPUT.mp4
```
