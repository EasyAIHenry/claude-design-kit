---
name: line-art-motion
description: Use when a hero, feature block or empty state needs a clean line drawing that moves with the cursor.
---

# Line art that follows the cursor

## Ten rules
1. One drawing, one idea. Draw the thing the page is about.
2. One stroke width (2px) and one colour. No fills, no gradients.
3. Round line caps and joins.
4. Use SVG paths, not images, so it stays sharp and weighs under 20 KB.
5. Move by at most 12px at the strongest point. Subtle beats showy.
6. Ease towards the target (about 10% of the gap per frame), never snap.
7. Move layers by different amounts for depth: background 0.3, subject 1, foreground 1.6.
8. Pause the movement when the tab is hidden and when the user prefers reduced motion.
9. On touch screens, drop the cursor effect and show the drawing still.
10. The page must read perfectly with the drawing removed.

## Build
Copy `demo.html` from this folder, replace the `<g>` shapes with the project's drawing, keep the script. Check at 375px and 1280px wide.
