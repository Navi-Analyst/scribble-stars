# Scribble Stars

A free, ad-free learning app for kids in **Kindergarten through Grade 3**: handwriting (print and cursive), math, reading in English and Spanish, and drawing. Kids earn **gold stars** for work done on their own and **blue stars** for work done with help.

**Try it:** https://navi-analyst.github.io/scribble-stars/

Made by **Navi-analyst**. I designed it for my daughter, and built it with help from Claude (Anthropic).

Version 1.1 · December 2026

## What's new in 1.1

- **Writing pads fit the screen** in portrait and landscape, and line up when the device rotates.
- **Scroll without scribbling:** swiping on the empty part of a writing pad scrolls the page. Only touches near the letter or picture draw.
- **Voice choice:** pick the English and Spanish read-aloud voices in Settings.
- **Fewer repeats:** each topic avoids its last 10 problems. Shapes has 12 shapes (8 in Kindergarten).

## Grades

A grown-up picks the grade (K, 1, 2 or 3) in Settings. The grade changes the activities, the difficulty and the layout.

| | Letters | Math | Words |
|---|---|---|---|
| **K** | Print abc, ABC, 123, short print words | Count, add and subtract within 10, compare, shapes, make 10, count by 10s | K sight words (Dolch pre-primer and primer), ABC, 3-letter words, pictures |
| **1** | Print first (abc, ABC, 123, words), then cursive | Add (to two digits), subtract, 10 more/less, missing number, make 10, compare, shapes, tens and ones, skip counting, time, groups, halves and fourths | Grade 1 sight words, short sentences, ABC, pictures |
| **2** | Cursive, cursive words, print, print words | Two-digit add and subtract, 10/100 more or less, three-digit compare, place value, time to 5 minutes, money, arrays, fractions | Grade 2 sight words, sentences, "Spell it" |
| **3** | Cursive, cursive words, long cursive words | Times tables, division, fractions, three-digit add and subtract, time to the minute, money with dollars | Grade 3 sight words, longer sentences, "Spell it" |

## Features

- **Tracing:** the app shows how each letter is formed, the child traces it, and it scores 1–3 stars. It checks that the child starts at the right place. "No help" hides the guide.
- **Adaptive math:** each topic moves up a level after 5 right answers in a row on the first try, and down after repeated misses. A right answer after a wrong guess earns no star.
- **Reading support:** problems, hints and words are read aloud by the device's own voice. "Read & say" lets a grown-up award a star.
- **Draw:** 36 pictures in groups, plus turning your own photo into outlines to trace. Pictures, guide lines and scoring get harder with the grade.
- **For parents:** a grown-up lock (press and hold for 2 seconds) protects settings. Settings include finger or stylus mode (palm rejection with active pens), a warm "Cozy screen", eye-break reminders, and moving progress between devices with a progress code.

## Privacy

- **Works offline and sends no data.** There are no accounts, ads, tracking or analytics.
- A browser privacy rule (Content Security Policy) blocks the page from connecting to any other website.
- Progress is saved only in the browser on the device.
- Photos used for tracing are processed on the device and never uploaded or saved.

## How it's built

The app is one HTML file with plain HTML, CSS and JavaScript, and no libraries or downloaded fonts. Letters, pictures, clocks, coins and fractions are drawn with SVG. Photo outlines use edge detection running in the browser. A small service worker (`sw.js`) makes the app work offline and installs updates automatically.

## Install on a tablet or phone

Open the link in Chrome, Safari or Silk, then choose **Add to Home screen** from the browser menu.

## Update

Upload the new `index.html` to this repository. Installed copies update the next time they are opened online, or right away with **For grown-ups → Check for updates**.

## License

MIT License. You may use and change the code, but you must keep the copyright notice. See [LICENSE](LICENSE).
