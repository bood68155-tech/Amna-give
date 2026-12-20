# For Amna

A small animated greeting page.

1. A glowing pink pixel envelope marked **FOR YOU / AMNA** floats gently up and down: plum-to-violet paper with a light inner frame, a rose flap, violet folds, violet drop-shadowed letters that ripple like an old game's title screen, a beating heart, and twinkling pixel stars in gold, sky, lilac and pink. An **OPEN** button waits below.
2. The envelope flows, left to right, into the name **Amna**, which sways softly.
3. Letter by letter, the name drifts off as sparkling dust that gathers into the bouquet video's own blue butterfly, hovering right where the name was (`media/bouquet-*-intro-first.png`). The video then takes over: the same butterfly flaps, flies down, and rises again trailing the dust that builds the bouquet from the bottom up, then keeps circling it in a loop.
4. All along, faint pixel stars twinkle across the screen; opening the letter sends out a little burst of pixel hearts, and while the bouquet turns, petals and tiny hearts drift up past it.
5. Once the bouquet is whole, a game-style dialog box types out: *"This is for the sweetest and most beautiful girl in the world."* An original, gentle 8-bit tune (played live with Web Audio, nothing to download) starts with the OPEN tap and has an on/off button; tapping anywhere pops out little pixel hearts.
6. **PLAY AGAIN** crumbles the bouquet, as it looks at that moment, into particles that rebuild the envelope.

## Files

- `index.html`: the whole page (three.js from cdnjs, fonts from Google Fonts).
- `media/bouquet-wide-intro.mp4`, `media/bouquet-wide-loop.mp4`, `media/bouquet-wide-first.png`: the bouquet for wide screens (1920 x 1080) and its first frame.
- `media/bouquet-tall-intro.mp4`, `media/bouquet-tall-loop.mp4`, `media/bouquet-tall-first.png`: the bouquet for phones (720 x 1280) and its first frame.
- `og.jpg`: the link preview (the envelope).

The page picks the wide or tall cut by the screen's shape. All the videos have the page's background baked in, so they fill the screen with no blending, which keeps phones smooth; both videos are downloaded whole while the letter is showing, so the bouquet never waits to buffer. Each loop is 11 s and repeats without a seam.

## Credit

The bouquet videos are rendered from `lily_bouquet.py` by Halil Çolak ([halilcolak.dev](https://halilcolak.vercel.app)), whose site states "All rights reserved". The videos are framed closer and carry no on-screen text. This page is a personal gift; ask him before using the bouquet anywhere public.

## Run it

Open `index.html` through any static server (for example `npx serve .`), or host the folder on GitHub Pages or Vercel.
