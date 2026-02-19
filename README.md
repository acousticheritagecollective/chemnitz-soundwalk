# Soundwalking the Culture Trail Höhenweg

**Immersive 360° soundwalk with 4th-order ambisonics spatial audio — Chemnitz, European Capital of Culture 2025**

![capforvideocover](https://github.com/user-attachments/assets/0cc9777b-53eb-4f14-b628-051b5b86cab1)


## About

As part of Chemnitz's celebration as the [European Capital of Culture 2025](https://www.chemnitz2025.de/), this project is a free soundwalking experience along the Culture Trail Höhenweg 2025, bringing participants closer to the acoustic and cultural identity of this remarkable space.

Soundwalking, a practice developed by researcher Hildegard Westerkamp, combines active listening and walking to explore the auditory environment. Participants receive a brief introduction to the methodology and theory, then walk the trail while describing the spaces they hear — fostering active participation and the creation of different narratives associated with listening.

🎧 **[Experience it live →](https://acousticheritagecollective.org/chemnitz-soundwalk/)**

## Features

- **360° Video** — Equirectangular video capture of the full soundwalk route
- **4th-Order Ambisonics** — High-resolution spatial audio decoded in real-time in the browser via [Hoast360](https://github.com/nicola-music/hoast360)
- **Web-Based Playback** — No app installation required; runs directly in any modern browser
- **Interactive Navigation** — Click and drag to explore the 360° sound field (headphones recommended)
- **Binaural Version** — Alternative YouTube version with binaural audio for standard playback

## Tech Stack

- **Hoast360** — Higher-Order Ambisonics Streaming Toolkit for web-based spatial audio
- **Video.js** — HTML5 video player framework
- **Web Audio API** — Real-time ambisonics decoding and binaural rendering
- **HTML5 / CSS3 / Vanilla JS** — Lightweight, no build dependencies for the frontend

## Project Structure

```
├── index.html              # Main page
├── ahc.ico                 # Favicon
├── logo-header.png         # Acoustic Heritage Collective logo
├── logo-title.png          # Project title graphic
├── logo-footer.png         # Institutional logos (Chemnitz 2025, etc.)
├── logos.png                # Combined logos banner
├── portada.jpg              # Cover image
├── chemnitz.mp4            # Background video (not included in repo)
├── dist/
│   └── hoast360.bundle.js  # Hoast360 player bundle
├── media/
│   └── hoast_demo_o4/      # 4th-order ambisonics audio + 360° video segments
├── irs/                    # Impulse responses for ambisonics decoding (hosted remotely)
└── chemnitz01-09.jpg       # Photo gallery images
```

## Usage

1. Clone the repository
2. Serve locally (e.g., `python -m http.server 8000` or any static server)
3. Open in a modern browser
4. Click **Load**, then press **Play** on the 360° video
5. Click and drag to explore the spatial sound field

> ⚠️ **Headphones recommended** for the full spatial audio experience.

## Listen

- 🎧 [Bandcamp — Binaural Decoding](https://acousticheritagecollective.bandcamp.com/track/soundwalking-the-culture-trail-h-henweg-binaural-decoding-chemnitz-2025)
- ▶️ [YouTube — 360° Equirectangular + Binaural](https://www.youtube.com/watch?v=ptVYzOecgWg)

## Credits

A project by [Acoustic Heritage Collective](https://acousticheritagecollective.org/)

Commissioned as part of **Chemnitz European Capital of Culture 2025**, co-funded by the Federal Government Commissioner for Culture and Media, the Free State of Saxony, and the City of Chemnitz.

## License

This project is open source. Media assets (audio, video, images) are © Acoustic Heritage Collective.
