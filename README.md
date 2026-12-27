<p align="center"><img src="assets/banner.png" alt="10 website effects AI won't add unless you ask" width="100%"></p>

<p align="center">Made by <b>Salman | Design Engineer</b><br><a href="https://www.instagram.com/sal.growth_">Instagram</a> &nbsp;·&nbsp; <a href="https://www.tiktok.com/@sal.search_">TikTok</a> &nbsp;·&nbsp; <a href="https://youtube.com/@sal.growth">YouTube</a> &nbsp;·&nbsp; <a href="https://fizzyfinch.agency">Website</a></p>

<h3 align="center">Pick an effect. Copy the prompt. Give it to your AI agent.</h3>

<a id="effects"></a>

<table>
<tr>
<td width="50%" align="center"><a href="#1-paper-burn"><img src="assets/paper-burn.gif" alt="Paper burn demo" width="100%"></a><br><b>Paper burn</b></td>
<td width="50%" align="center"><a href="#2-sunset-scroll"><img src="assets/sunset-scroll.gif" alt="Sunset scroll demo" width="100%"></a><br><b>Sunset scroll</b></td>
</tr>
<tr>
<td width="50%" align="center"><a href="#3-glass-shatter"><img src="assets/glass-shatter.gif" alt="Glass shatter demo" width="100%"></a><br><b>Glass shatter</b></td>
<td width="50%" align="center"><a href="#4-silk-page"><img src="assets/silk-page.gif" alt="Silk page demo" width="100%"></a><br><b>Silk page</b></td>
</tr>
<tr>
<td width="50%" align="center"><a href="#5-flashlight-mode"><img src="assets/flashlight-mode.gif" alt="Flashlight mode demo" width="100%"></a><br><b>Flashlight mode</b></td>
<td width="50%" align="center"><a href="#6-particle-text"><img src="assets/particle-text.gif" alt="Particle text demo" width="100%"></a><br><b>Particle text</b></td>
</tr>
<tr>
<td width="50%" align="center"><a href="#7-pond-ripple"><img src="assets/pond-ripple.gif" alt="Pond ripple demo" width="100%"></a><br><b>Pond ripple</b></td>
<td width="50%" align="center"><a href="#8-portal-zoom"><img src="assets/portal-zoom.gif" alt="Portal zoom demo" width="100%"></a><br><b>Portal zoom</b></td>
</tr>
<tr>
<td width="50%" align="center"><a href="#9-ink-reveal"><img src="assets/ink-reveal.gif" alt="Ink reveal demo" width="100%"></a><br><b>Ink reveal</b></td>
<td width="50%" align="center"><a href="#10-liquid-glass"><img src="assets/liquid-glass.gif" alt="Liquid glass demo" width="100%"></a><br><b>Liquid glass</b></td>
</tr>
</table>

## How to use these

1. Click any effect above to jump to its prompt.
2. Copy it with the button in the corner of the box.
3. Change anything in `[brackets]` to fit your site.
4. Add the [finishing prompt](#finishing-prompt) at the end.

---

## 1. Paper burn

**Your page catches fire and the next one is underneath.**

```text
Add a paper burn transition between [first section] and [second section].
The first section should look like a sheet of paper that catches fire at the
bottom right corner and burns away, revealing the second section underneath.
Build it as a WebGL fragment shader with both sections as textures. Use
layered noise for an uneven burn edge. Ahead of the edge, the paper browns,
then chars to black. On the edge, add a thin glowing orange line with small
flames licking upward, plus a few drifting embers and bits of ash. Let the
fire cast a warm glow on the section below. Tie the burn to scroll, about
one screen of scrolling, and make it reverse when I scroll back up. It must
look like real fire, not an orange gradient.
```

<p align="right"><a href="#effects">Back to all effects</a></p>

---

## 2. Sunset scroll

**Scroll, and day turns into night.**

```text
Build a hero section where scrolling turns day into night. Use two photos of
[place] from the same angle, one by day and one at night with its lights on,
and align them exactly. Cut out the building so the sky is a separate layer.
Pin the hero for about two screens of scroll. As I scroll, the sky goes from
blue to a warm sunset to deep night with faint stars, the sun sinks behind
the building, and the building's light turns golden. Then blend in the night
photo so the brightest lamps come on first. Put one huge serif word behind
the building that changes with the time: [day], [evening], [night]. Smooth
the scroll progress so nothing jumps. If I haven't given you photos, ask me
for them.
```

<p align="right"><a href="#effects">Back to all effects</a></p>

---

## 3. Glass shatter

**One click and the whole page breaks.**

```text
Make [this section] shatter like glass when it is clicked, revealing [next
section] behind it. Use WebGL. On click, cracks spread outward from the
exact click point in under 0.2 seconds, with small shards near the impact
and bigger ones further out. Hold for about half a second so the cracks can
be seen. Then the pieces break loose, starting at the impact, and fall with
gravity, each spinning in 3D at its own speed. Every shard keeps its part of
the page image, with bright cut edges, a slight refraction, a glint as it
turns and a soft shadow on the section below. The next section brightens and
settles into place as the glass clears. Links on it must work afterwards.
```

<p align="right"><a href="#effects">Back to all effects</a></p>

---

## 4. Silk page

**Grab the page and pull it like cloth.**

```text
Make [this section] behave like a sheet of silk hanging from its top edge.
Use Three.js or raw WebGL with a real cloth simulation: a grid of about 80
by 45 points, Verlet integration, and distance constraints solved several
times per frame. Pin the top row. Use an image of the section as the cloth
texture. It moves gently as if in a light breeze. When I press and drag, the
cloth is grabbed at that point, stretches into folds, and swings back when I
let go. Recalculate the normals every frame and light it from the top left
with a soft satin shine, so the folds are clearly visible. Add a soft shadow
on the wall behind. Support touch dragging without blocking page scroll.
```

<p align="right"><a href="#effects">Back to all effects</a></p>

---

## 5. Flashlight mode

**The site is dark. Your cursor is the torch.**

```text
Make [this section] almost completely dark, with the cursor acting as a
flashlight that reveals the page. Use a WebGL shader over an image of the
section. The beam has a bright warm centre, a softer outer circle, a faint
ring near its edge and light that spills a little further out. Let the beam
trail slightly behind the cursor so it feels like it has weight. Add faint
dust that is only visible inside the light. When the section comes into
view, flicker the light once as it turns on. Hide something worth finding in
the dark: [headline or image]. On touch screens the light follows the
finger, and drifts slowly by itself until the first touch. Keep the real
text in the HTML for screen readers.
```

<p align="right"><a href="#effects">Back to all effects</a></p>

---

## 6. Particle text

**A headline that scatters and comes back.**

```text
Turn the headline "[your word]" into particles that scatter when the mouse
moves through them and then reform. Draw the word in a bold font on a hidden
canvas, sample its pixels, and create one particle for every second pixel.
Render them as WebGL points so it stays smooth. Each particle remembers its
home position. A fast mouse pushes nearby particles away and drags them
along its path. While loose, they swirl like dust. When the mouse stops,
they spring home and the word is perfectly readable again. Colour them in a
gradient from [amber] to [coral] to [violet], with a few larger bright
sparks, on a dark background. Use fewer particles on phones. Keep a real h1
in the HTML.
```

<p align="right"><a href="#effects">Back to all effects</a></p>

---

## 7. Pond ripple

**Touch the page and it moves like water.**

```text
Make [this image or section] react like the surface of a pond. Use WebGL
with a real ripple simulation: a low resolution height map of about 384 by
216, updated with the 2D wave equation and slight damping. Moving the mouse
leaves a gentle wake, and a click drops a stronger ring that spreads and
fades. Use the slope of the water to bend the image underneath, split the
colours very slightly at the steep parts, and add soft highlights from the
top left. Keep a tiny constant movement so the water never looks frozen.
Text in the image should bend with the water but become readable again
within about two seconds. Buttons on top must stay still and clickable.
Support touch.
```

<p align="right"><a href="#effects">Back to all effects</a></p>

---

## 8. Portal zoom

**Scroll straight into a photo.**

```text
Build a scroll section where the visitor travels into a photo. Start with a
plain page: a tall framed photo in the centre with a word on each side,
"[Step]" and "[inside]". Pin the section for about two screens. As I scroll,
the words fade, the frame grows until it fills the screen, and the camera
keeps moving forward through the photo. Use two layers for depth: a cut-out
foreground, such as a [window or archway], and the view behind it. The
foreground must zoom much faster than the background, so it feels like
walking through and not like enlarging a picture. Zoom towards the opening,
ease in and out, and end on the background view as the start of [next
section]. It must reverse smoothly.
```

<p align="right"><a href="#effects">Back to all effects</a></p>

---

## 9. Ink reveal

**Ink spreads and shows a second image.**

```text
Reveal a second image underneath [first image] with spreading ink. Use
WebGL. As the mouse moves over the image, it leaves drops of ink along its
path. Each drop grows quickly at first, then slows down. Merge drops that
touch into one shape, and distort the edges with layered noise so they look
like ink soaking into wet paper, never like clean circles. Show [second
image] inside the ink. Keep a dark blue-black wet band along the edge, and
darken the first image slightly just outside it. The ink stays for [5
seconds], then slowly dries back. Both images need the same size and
framing. On touch screens the ink follows the finger.
```

<p align="right"><a href="#effects">Back to all effects</a></p>

---

## 10. Liquid glass

**A menu that bends everything behind it.**

```text
Give my site a floating navigation bar made of liquid glass. The page behind
it must actually bend through it, not just blur. Use a rounded pill shape.
Near its edges, refract the content strongly, with a slight colour split.
Keep the centre almost clear so the links stay readable. Add a thin bright
rim that is strongest at the top left, a soft inner shine and a light shadow
below. Add a small glass drop that follows the cursor, magnifies what is
under it, and melts into the bar when the two get close. Use WebGL, or an
SVG displacement filter where the browser supports it, and fall back to a
simple frosted bar elsewhere. Check that the links are readable over both
light and dark sections.
```

<p align="right"><a href="#effects">Back to all effects</a></p>

---

## Finishing prompt

**Paste this at the end of any prompt above.**

```text
Before you finish: match my site's existing fonts, colours and framework.
Keep it smooth on a mid-range phone, and pause the effect when it is off
screen. If the visitor has reduced motion turned on, show a simple fade
instead. Then open the page in a browser, try the effect yourself, and fix
anything that looks fake or stutters.
```

---

<p align="center"><b>Built something with these? Tag me, I want to see it.</b><br><a href="https://www.instagram.com/sal.growth_">Instagram</a> &nbsp;·&nbsp; <a href="https://www.tiktok.com/@sal.search_">TikTok</a> &nbsp;·&nbsp; <a href="https://youtube.com/@sal.growth">YouTube</a> &nbsp;·&nbsp; <a href="https://fizzyfinch.agency">Website</a></p>
