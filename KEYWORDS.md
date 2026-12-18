# 8 words that make AI built websites look expensive

AI site builders (Claude, ChatGPT, Base44, Lovable, v0, Cursor and the rest) know the names of design effects. If you say "make it look modern" you get the default look. If you use the real name, you get the real effect.

Below is one copy-paste prompt per effect. Paste it after you describe your site, or use it to change a page you already have.

Want to see all 8 first? Open `words-demo/index.html` in your browser. It is one file with every effect working, no libraries and nothing loaded from the internet.

---

## 1. Parallax scroll

Things in the background move slower than things in the front when you scroll, so the page feels like it has depth.

```
Add a parallax scroll effect to the hero section. Put 3 decorative layers behind
the headline and move each one at a different speed as I scroll (slow, medium,
fast) so the hero feels deep. Use transform: translate3d and requestAnimationFrame
so it stays smooth. Keep the text easy to read the whole time, and turn the effect
off for people who have "reduce motion" switched on.
```

## 2. Bento grid

A grid of rounded tiles in different sizes, like a bento lunch box. Good for features, stats and portfolios.

```
Lay out the features section as a bento grid. Use CSS grid with 4 columns and
tiles of mixed sizes: one large 2x2 tile for the main feature, two wide 2x1
tiles, and a few 1x1 tiles. Rounded corners around 20px, a 14px gap, one idea
per tile, and a small lift on hover. On mobile, collapse it to 2 columns.
```

## 3. Glassmorphism

A card that looks like frosted glass: see-through, blurred behind, with a thin light edge.

```
Style the card with glassmorphism. Semi-transparent white background at about
10% opacity, backdrop-filter: blur(20px), a 1px border in white at 25% opacity,
and a soft shadow. Put 2 or 3 blurred colour shapes behind the card so the
frosted effect is visible. Make sure the text on the card still has strong
contrast.
```

## 4. Magnetic button

A button that leans toward your cursor when you get close, then springs back.

```
Make the main call-to-action a magnetic button. When my cursor is near it, the
button should move toward the cursor by about 30% of the distance, and the label
inside should move a little less so it feels layered. When the cursor leaves,
spring it back to centre with a smooth ease. Plain JavaScript, no library. Skip
the effect on touch screens.
```

## 5. Text scramble

Letters flicker through random characters and then settle into the real words.

```
Add a text scramble effect to the main headline. On page load, show random
uppercase letters and symbols that resolve into the real text from left to right
over about 0.8 seconds. Replay it when I hover the headline. Use a monospace font
for that headline so the letters do not jump around, and keep the real text in
the HTML so screen readers and search engines can read it.
```

## 6. Marquee

A strip of text or logos that slides sideways forever. Used for client logos, skills and taglines.

```
Add a marquee strip under the hero: one row of my keywords scrolling to the left
in an endless loop. Build it with a CSS keyframe animation on a track that holds
two copies of the content, so the loop has no visible jump. About 20 seconds per
loop, pause on hover, and stop the animation for "reduce motion" users.
```

## 7. Sticky scroll

One part of the screen stays pinned while the rest scrolls past it. Good for explaining something in steps.

```
Build a sticky scroll section with two columns. The left column has a visual
panel that uses position: sticky and stays pinned while I scroll. The right
column has 4 steps, each about one screen tall. When a step reaches the middle of
the screen, update the pinned panel to match it (new number, new colour) and dim
the other steps. Use IntersectionObserver. On mobile, stack the columns.
```

## 8. Grain texture

A fine layer of film-like noise over the page. It takes the plastic look off flat colours and gradients.

```
Add a subtle grain texture over the whole page. Use an inline SVG feTurbulence
noise filter on a fixed, full-screen layer with pointer-events: none, opacity
around 0.15 and mix-blend-mode: overlay. Do not load an image file for it. It
should be barely noticeable: I want to feel it, not see it.
```

---

## Use them together

```
Build a landing page for [your product]. Dark theme. Use a parallax scroll hero
with a text scramble headline, a marquee strip of keywords under it, a bento
grid for the features, one glassmorphism card for the pricing, a sticky scroll
section that explains how it works in 4 steps, a magnetic button for the main
call to action, and a subtle grain texture over the whole page. No stock photos.
Keep it fast and make it work on mobile.
```

## Tips

- Pick 2 or 3 per page. All 8 at once is a lot. The demo does it only to show them side by side.
- Ask for one effect at a time. It is easier to fix when something looks off.
- If the result is too much, say "make it more subtle" or name a number, like "half the movement".
- Results depend on the tool you use. These prompts describe the effect clearly, but you may still need a follow-up message or two.
