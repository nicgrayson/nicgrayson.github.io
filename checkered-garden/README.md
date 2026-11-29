# Checkered Garden — Color Studio

A single-file, offline web app for auditioning the five fabrics in a Checkered Garden quilt block, then repeating those blocks in a quilt layout.

Open `index.html` in any modern browser. There is no install, build step, or network dependency.

## What it does

- Edit fabrics **A–E** with a hex field or the browser color picker; the block updates live.
- Keep multiple **colorways** (sets of five colors) and switch between them.
- **Surprise me** generates a random harmonious palette; **Reset** restores the tutorial colors.
- Preview the block with optional **seam lines**.
- Build a **quilt grid** (1–10 rows/columns). Click a square to place the active colorway, right-click to clear it. Fill, randomize, or clear the whole quilt.
- A **contrast check** flags neighboring fabrics (A–B, B–C, C–D, D–E) whose colors are too similar.
- A **fabric estimate** shows how many squares and how much yardage to buy for each distinct fabric, for one block or the whole quilt.
- Export the block or quilt as **SVG**, colorways as **CSV**, or everything as a **JSON** save file (which can be loaded back).
- Changes are saved automatically in browser local storage.

## Fabric estimates

The **Fabric needed** panel reads the same block pattern as the preview, so it follows any changes to the layout. Choose **Whole quilt** to count every placed block, or **Active colorway · 1 block** for a single block of the color being edited. If the quilt is empty, whole-quilt mode falls back to one block of the active colorway. Fabrics with the same hex color are combined, so each row is one actual fabric rather than just a letter.

The defaults are a 2½″ cut square (14½″ unfinished / 14″ finished block), 42″ of usable fabric width, and 10% waste. Yardage assumes squares cut in strips across the fabric width; **Buy** rounds up to the nearest ⅛ yard. Adjust the cut size, fabric width, and waste inline, then round up further if you need to match a directional print.

## How the block is modeled

Based on [Film in the Fridge's Checkered Garden tutorial](https://filminthefridge.com/2017/03/06/checkered-garden-a-tutorial/), this version uses a simplified **all-squares** 7 × 7 grid instead of the tutorial's diagonally cut square-in-a-square corners:

```
A A B C B A A
A B C D C B A
B C D E D C B
C D E D E D C
B C D E D C B
A B C D C B A
A A B C B A A
```

Each 2 × 2 corner has color A in A1, A2 and B1, and color B in B2 (the square nearest the block center). Colors radiate inward through C and D to the E square at the center.

To change the patch layout, edit the `BLOCK_PATTERN` matrix in `index.html`. Both the block preview and the fabric estimates use it.
