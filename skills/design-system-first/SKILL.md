---
name: design-system-first
description: Use when building screens for an app or dashboard. Sets up one small design system first, then builds every screen only from it.
---

# Design system first

Never design a screen from scratch. Make the system, then use only the system.

## Step 1: write `design-system.md` in the project root (once)
Fill every line. Keep it short.
- **Colours**: one background, one surface, one text, one muted text, one accent, one danger. Give hex values. No other colours.
- **Type**: one font family. Sizes: 12, 14, 16, 20, 28, 40. Weights: 400 and 600 only.
- **Space**: multiples of 4 only (4, 8, 12, 16, 24, 32, 48, 64).
- **Radius**: one value for inputs and buttons, one for cards.
- **Components**: list the parts you allow (Button, Input, Card, Table, Modal, Tabs, Badge, Toast). One line each: what it is for.

Put the values into CSS variables in `tokens.css` and import it everywhere.

## Step 2: build only from the list
- Before you write any UI, list which allowed components the screen needs.
- If a screen needs a part that is not on the list, stop and ask whether to add it to `design-system.md`. Do not invent a one-off.
- No inline colours, no spacing outside the scale, no new font sizes.

## Step 3: check
Search the code for any hex, pixel or font value that is not a token. Replace each with the token. Report what you changed.
