# Dragon companions portrait journey — production QA

## Provenance

- Source (kept outside this repository): `/Users/dinosaurbaby/Projects/media/ai-generated-videos/20260729_004646_ai-generated-video-portrait-91s-051-be6b814e.mp4`
- Source SHA-256: `b1bde2c007d998608ead38ad2dd02abef8105aa5d99b0c6449b42e95310b351a`
- Source: H.264 High, yuv420p, 720x974, progressive 24 fps; AAC-LC stereo, 48 kHz; 90.625 s; 64,002,975 bytes.
- Production asset: `assets/videos/dragon-companions-portrait-journey.mp4`
- Production SHA-256: `8675036971b1dcd8a7d701f46efbb709036c469307ee21cdc5ff2b810acd2631`
- Poster: `assets/videos/dragon-companions-portrait-journey-poster.webp` — 720x974 WebP, 128,070 bytes, extracted at 00:00:36.250.

The source was read in place and was not copied into the repository.

## Production specification

- MP4: 22,244,462 bytes (21.21 MiB), below the 25 MiB static-asset limit.
- Video: H.264 High, yuv420p, 720x974, progressive, 24/1 fps; average video bit rate 1,829,635 bit/s.
- Audio: AAC-LC, 48 kHz, stereo, 128,188 bit/s.
- Duration: 90.700 s. `moov` starts at byte 36 and `mdat` at byte 64,439: faststart is present. No rotation side-data was emitted.
- Bit-rate method: libx264 slow two-pass constrained VBR (`-b:v 1850k -minrate 1850k -maxrate 1850k -bufsize 3700k`), then AAC 128k. The vertical source canvas and burned-in subtitles are retained without crop.

## Audio measurement

Source loudnorm scan: -12.84 LUFS integrated, -2.84 dBTP, 24.30 LU LRA. The second pass used `loudnorm=I=-16:TP=-1.5:LRA=11` with its measured values.

Final-file loudnorm rescan: **-15.97 LUFS integrated, -1.68 dBTP, 20.90 LU LRA** — effectively at the -16 LUFS web target and below the -1.5 dBTP ceiling.

## Validation

- `ffprobe` confirmed the stated codecs, profile, dimensions, frame rate, progressive field order, 48 kHz stereo, and no rotation side data.
- `ffmpeg -v error -i <asset> -map 0 -f null -` exited 0 for the whole file with **0 error lines**.
- `source-contact-sheet.webp` and `production-contact-sheet.webp` each show five evenly spaced frames; they support the visual review.

## Reproducible command shape

```sh
ffmpeg -noautorotate -i SOURCE -map 0:v:0 -c:v libx264 -preset slow \
  -profile:v high -pix_fmt yuv420p -r 24 -fps_mode cfr -b:v 1850k \
  -minrate 1850k -maxrate 1850k -bufsize 3700k -pass 1 -an -f mp4 /dev/null
ffmpeg -noautorotate -i SOURCE -map 0:v:0 [same video options] -pass 2 \
  -map 0:a:0 -af 'two-pass loudnorm' -c:a aac -b:a 128k -ar 48000 -ac 2 \
  -movflags +faststart OUTPUT.mp4
```
