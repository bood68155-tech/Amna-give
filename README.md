# For Amna

A small animated greeting page.

1. A pink pixel envelope marked **FOR YOU / AMNA** waits with an **OPEN** button.
2. The envelope's particles write **Amna**, left to right.
3. The name drifts away as dust, left letters first; the dust then gathers into the bouquet's first frame, building it from the bottom up, and the bouquet video carries on from that frame: pink lilies and roses drawn in tiny code characters, on the same plum background, turning with a blue butterfly.
4. **PLAY AGAIN** crumbles the bouquet, as it looks at that moment, into particles that rebuild the envelope.

## Files

- `index.html`: the whole page (three.js from cdnjs, fonts from Google Fonts).
- `media/bouquet-wide-loop.mp4`, `media/bouquet-wide-first.png`: the bouquet for wide screens (1920 x 1080) and its first frame.
- `media/bouquet-tall-loop.mp4`, `media/bouquet-tall-first.png`: the bouquet for phones (720 x 1280) and its first frame.
- `og.jpg`: the link preview (the envelope).

The page picks the wide or tall cut by the screen's shape. Each loop is 11 s and repeats without a seam.

## Credit

The bouquet videos are rendered from `lily_bouquet.py` by Halil Çolak ([halilcolak.dev](https://halilcolak.vercel.app)), whose site states "All rights reserved". The videos are framed closer and carry no on-screen text. This page is a personal gift; ask him before using the bouquet anywhere public.

## Run it

Open `index.html` through any static server (for example `npx serve .`), or host the folder on GitHub Pages or Vercel.
