# Happy Birthday Shivu ❤️

A romantic, interactive birthday surprise website, built as a single `index.html` with HTML5, CSS3 and vanilla JavaScript. It has no build step, no frameworks and no paid libraries. It's hosted on Netlify.

## The experience

1. **Welcome screen**: "Something Special For You ❤️" appears letter by letter above a glowing, beating heart. "Open Your Surprise" starts everything.
2. **Birthday celebration**: an animated "Happy Birthday Shivu ❤️" heading, a three-tier cake with flickering candles (tap to blow them out), floating balloons you can pop, confetti, fireworks and the birthday message.
3. **Photo gallery**: five polaroid-style glass frames with heart pins, hover animations and a full-screen viewer with swipe and arrow-key support.
4. **Special message**: a love letter with a wax seal that types itself out when it scrolls into view.
5. **Background music**: a floating Play/Pause control. Music starts only after the visitor clicks "Open Your Surprise".
6. **Surprise gift**: a wiggling gift box. Its lid flies off in a burst of hearts, light rays and confetti, and then the gift message appears.
7. **Final wish**: "Once Again, Happy Birthday Shivu!" with neon glow, rising hearts, continuous fireworks and "Made With Love, Just For You ❤️".

Tapping anywhere on the page releases a few small hearts.

## Adding your own photos

Put five photos in the `photos/` folder with these names:

```
photos/photo1.jpg
photos/photo2.jpg
photos/photo3.jpg
photos/photo4.jpg
photos/photo5.jpg
```

To use other file names, formats or captions, edit the `CONFIG` block at the top of the `<script>` in `index.html`. Missing photos show a styled heart placeholder, so the page always looks finished. On Netlify, photos are resized and converted to WebP automatically through the Netlify Image CDN, so large phone photos still load quickly.

## Adding your own music

Put a song at `music/romantic.mp3`, or change `CONFIG.music` to another path. If no file is found, the site plays a soft music-box melody it generates itself, so there is always music.

## Running locally

Open `index.html` in a browser, or serve the folder with any static server:

```
npx serve .
# or
netlify dev
```

## Deploying

`netlify.toml` publishes the project root as-is. There's nothing to build.
