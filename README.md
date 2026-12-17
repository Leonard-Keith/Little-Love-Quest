# The Little Love Quest ♡

A cozy, single-file interactive web experience made as a 1st monthsary gift for **Charmaine**. Built with pure HTML, CSS, and JavaScript—no frameworks, build steps, or external dependencies required.

## ✨ Features

- **World One — The Garden of Us:** Three lighthearted mini-quests (*Petal Puzzle*, *Heart's Riddle*, and *Message in a Bottle*) to collect hearts and track progress.
- **World Two — The Sky of Memories:** Three interactive cloud cards that reveal sweet reminders when tapped.
- **World Three — The Starry Promise:** A heartfelt 1st monthsary letter, a confession panel, and an editable *Memory Corner*.
- **Hidden Garden (Secret #1):** Tap the glowing moon (`🌙`) on the welcome screen to enter a secret area with two mini-puzzles:
  1. Riddle answer: `SHADOW`
  2. Alphabet cipher (`2 · 1 · 2 · 25`): `BABY`
- **Animated Blooming Bouquet:** Solving both secret puzzles unlocks a TikTok-style animated SVG flower bouquet with drawing stems, blooming roses and lavender blossoms, eucalyptus leaves, baby's breath, twinkling stars, drifting petals, a satin bow, and tap-to-burst hearts.
- **Official Unrefusable Pass (Secret #2):** A second, non-obvious secret card awarding Charmaine one request that can *never* be refused, styled with a holographic foil shimmer and claim stamp animation.
  - **How to unlock:** Inside *The Hidden Garden*, either tap the `🌙` next to `"The Hidden Garden"` **3 times**, or tap the tiny `♡` at the very end of the bouquet caption.

## 🚀 How to Run

1. Save the HTML code as `index.html`.
2. Double-click `index.html` to open it in any modern web browser (desktop or mobile).
3. *(Optional)* Host it for free using **GitHub Pages**, **Netlify**, or **Vercel** to share a link.

## 🛠️ Customization

- **Letter & Memories:** Edit the text inside `<div class="letter">` and the `<input>` `value` attributes in `.editbox`.
- **Colors & Fonts:** Adjust the CSS variables inside `:root` at the top of `<style>`.
- **Bouquet Flowers:** Modify the `flowers` array inside `renderBouquetFlowers()` in the `<script>` tag.
- **Pass Card Wording:** Edit the text inside `#passOverlay`.

## 💌 Note

Made with love, from one side of the distance to the other. ♡