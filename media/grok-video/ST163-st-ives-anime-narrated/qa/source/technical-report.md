# ST163 St Ives anime narrated — integration QA

- Source: `/Users/dinosaurbaby/Projects/media/ai-generated-videos/20260805_211305_stives-cornwall-anime-narrated-uk-travel-20260722-v2-163s-ec8f5fec.mp4`
- Source SHA-256: `ec8f5fec3f40b7b2d509d2cf0e6eaf82bcc15ad04fb8dc4fedc5db561bc38275`
- Production asset: `assets/videos/st-ives-cornwall-anime-narrated.mp4`
- Production SHA-256: `6ad70a6f3709bc6e83c327cecc82c5832def729245e2c814218c7273f80060eb`
- Poster: `assets/videos/st-ives-cornwall-anime-poster.jpg`
- Container/codecs: MP4, H.264 High, AAC LC stereo
- Video: 1280×720, 30 fps
- Duration: 162.704 seconds
- Production size: 19,006,649 bytes
- Audio: 48 kHz stereo, AAC 96 kb/s
- Delivery: H.264 web derivative with `+faststart`; the original 127 MB source stays outside the static site

The production derivative keeps the source dimensions, frame rate, complete narration track, and a web-safe file size for static hosting. The page uses `preload="metadata"` and does not autoplay this long-form narrated piece.
