# For Amna

A small animated greeting page.

1. A pink pixel envelope marked **FOR YOU / AMNA** waits with an **OPEN** button.
2. The envelope breaks into a swirl of particles that spell **Amna**.
3. The name turns into dust that follows a blue butterfly's trail and builds a bouquet of pink lilies and roses, drawn in tiny code characters, on the same plum background. The bouquet keeps turning.
4. **PLAY AGAIN** crumbles the bouquet, as it looks at that moment, into particles that rebuild the envelope.

## Files

- `index.html`: the whole page (three.js from cdnjs, fonts from Google Fonts).
- `media/bouquet-wide-*.mp4`: the bouquet for wide screens (1920 x 1080).
- `media/bouquet-tall-*.mp4`: the bouquet for phones (720 x 1280).

The page picks the wide or tall cut by the screen's shape. Each cut is an opening (4 s) followed by a loop (11 s) that repeats without a seam.

## Credit

The bouquet videos are rendered from `lily_bouquet.py` by Halil Çolak ([halilcolak.dev](https://halilcolak.vercel.app)), whose site states "All rights reserved". The videos are framed closer and carry no on-screen text. This page is a personal gift; ask him before using the bouquet anywhere public.

## Run it

Open `index.html` through any static server (for example `npx serve .`), or host the folder on GitHub Pages or Vercel.
