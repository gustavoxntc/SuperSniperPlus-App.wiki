# Advanced Selection Tools

SuperSniperPlus includes a professional-grade selection engine. These tools allow you to isolate exact areas for cropping, blurring, or painting without going over the edges.

## Selection Types
1. **Rectangular Selection:** Draw a standard bounding box.
2. **Freehand Lasso:** Draw freehand to outline complex objects.
3. **Polygonal Lasso:** Click point-by-point to draw straight-edged shapes. (Right-click to cancel, click the starting point to close the polygon).
4. **Magic Wand:** Click on a color to select all adjacent pixels of similar value.
   * *Tip:* You can adjust the **Tolerance** on the floating toolbar. If it selects too much, lower the tolerance. If it selects too little, increase it.

## Painting Inside Selections (Clipping Masks)
Drawing tools respect selection boundaries. If you have an active selection (indicated by a dashed line) and use the **Brush**, **Marker**, or **Highlighter**, the ink will be contained and will not bleed outside the selected area.

## Invert Selection
If you have an object on a solid background, it is often easier to select the background using the Magic Wand. Once the background is selected:
1. **Right-click** anywhere on the image.
2. Click **"Invert Selection"**.
3. Your object is now perfectly outlined. You can press `Ctrl + C` to copy it, or paint over it without affecting the background.

## Multi-Selection
You can select multiple separate areas at once by holding down the `Shift` key while using the marquee or lasso tools.