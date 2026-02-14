CHROMA — Language Specification v1.0

Pixel Control Language

---

0. PREFACE

Chroma speaks to pixels directly.

No functions.
No variables.
No loops.
No C.
No JavaScript.
No syntax you have ever seen.

Every pixel is a citizen.
Every channel is a dimension.
Every image is a society of colors.

You don't write code.
You write constitutions for pixels.

Every pixel answers. Every pixel obeys.

---

1. THE ALPHABET

1.1 Core Symbols

```
◉  = pixel (the atom)
◔  = red channel
◑  = green channel
◕  = blue channel
◌  = alpha channel

▧  = image (grid of pixels)
▦  = layer
▥  = mask
▤  = selection

↑  = increase / add
↓  = decrease / subtract
→  = becomes / transforms to
←  = takes from
↔  = swap / exchange
↺  = rotate
↻  = repeat / cycle

⊕  = combine / blend
⊗  = multiply / mask
⊘  = divide / separate
⌂  = home / origin
⌘  = command / operation
```

1.2 Channel Identifiers

```
R = ◔ (red)
G = ◑ (green)
B = ◕ (blue)
A = ◌ (alpha)
X = x-coordinate
Y = y-coordinate
```

---

2. PIXEL STRUCTURE

2.1 The Pixel Declaration

```
◉ [◔ ◑ ◕ ◌]
```

Every pixel contains:

· Red channel glyph
· Green channel glyph
· Blue channel glyph
· Alpha channel glyph
· Surrounded by the pixel circle

Example - a red pixel:

```
◉ [◔:255 ◑:0 ◕:0 ◌:255]
```

2.2 Channel Ranges

```
◔:0..255     // 8-bit integer
◔:0.0..1.0   // float normalized
◔:0..65535   // 16-bit integer
◔:-∞..∞      // HDR floating point
```

2.3 Empty Pixel

```
◉ [∅]
```

The void pixel. Complete transparency. Nothingness.

---

3. IMAGE STRUCTURE

3.1 Image Declaration

```
▧ name {
    W × H    // width × height in pixels
    ◉ ...    // pixels are here
}
```

Example:

```
▧ photograph {
    1920 × 1080
    ◉ ...
}
```

3.2 Pixel Coordinates

Every pixel knows its position:

```
X = horizontal coordinate (0 to W-1)
Y = vertical coordinate (0 to H-1)
```

Coordinate access:

```
◉.X    // returns x-coordinate of this pixel
◉.Y    // returns y-coordinate of this pixel
```

Special positions:

```
⌂     = origin pixel at (0,0)
⌂.X   = 0
⌂.Y   = 0
```

3.3 Pixel Grid

A 3×3 image with coordinates:

```
▧ grid {
    3 × 3
    
    (0,0) ◉ [◔:255 ◑:0 ◕:0]    (1,0) ◉ [◔:0 ◑:255 ◕:0]    (2,0) ◉ [◔:0 ◑:0 ◕:255]
    (0,1) ◉ [◔:255 ◑:255 ◕:0]  (1,1) ◉ [◔:255 ◑:0 ◕:255]  (2,1) ◉ [◔:0 ◑:255 ◕:255]
    (0,2) ◉ [◔:255 ◑:255 ◕:255] (1,2) ◉ [◔:128 ◑:128 ◕:128] (2,2) ◉ [◔:0 ◑:0 ◕:0]
}
```

3.4 Pixel Addressing

Access any pixel by coordinates:

```
▧.◉(X,Y)    // pixel at coordinates (X,Y)
▧.◉(0,0)    // top-left pixel
▧.◉(W-1,0)  // top-right pixel
▧.◉(0,H-1)  // bottom-left pixel
▧.◉(W-1,H-1) // bottom-right pixel
```

---

4. PIXEL COMMANDS

4.1 Universal Command Structure

```
[condition] → ◉ [channel:value channel:value ...]
```

Every pixel that matches the condition transforms according to the channel assignments.

4.2 Targeting All Pixels

```
∀ → ◉ [◔:255 ◑:255 ◕:255]
```

Every pixel becomes white.

```
∀ → ◉ [◔:0 ◑:0 ◕:0]
```

Every pixel becomes black.

4.3 Targeting by Channel Value

```
[◔ > 200] → ◉ [◔:255 ◑:0 ◕:0]
```

Every pixel with red > 200 becomes pure red.

```
[◔ < 50 AND ◑ < 50 AND ◕ < 50] → ◉ [◔:255 ◑:255 ◕:255]
```

Every dark pixel becomes white.

4.4 Targeting by Position

```
[X < 100] → ◉ [◔:255 ◑:0 ◕:0]
```

All pixels in the left 100 columns become red.

```
[Y > 500] → ◉ [◔:0 ◑:0 ◕:255]
```

All pixels below row 500 become blue.

```
[X > 500 AND X < 1000] → ◉ [◔:0 ◑:255 ◕:0]
```

A vertical green strip from column 500 to 1000.

4.5 Complex Targeting

```
[X = Y] → ◉ [◔:255 ◑:0 ◕:255]
```

Pixels on the main diagonal become magenta.

```
[X + Y < 100] → ◉ [◔:255 ◑:255 ◕:0]
```

Pixels near the top-left corner become yellow.

```
[X × Y < 10000] → ◉ [◔:0 ◑:255 ◕:255]
```

Pixels in a hyperbolic region become cyan.

---

5. CHANNEL TRANSFORMATIONS

5.1 Direct Assignment

```
∀ → ◉ [◔:255]
```

All red channels become 255 (other channels unchanged).

```
∀ → ◉ [◔:0 ◑:0 ◕:0]
```

All channels become zero (black).

5.2 Relative Modification

```
∀ → ◉ [◔:◔ + 50]
```

Increase red by 50 for every pixel.

```
∀ → ◉ [◔:◔ × 1.2]
```

Multiply red by 1.2 (brighten red channel).

```
∀ → ◉ [◔:255 - ◔]
```

Invert red channel.

5.3 Channel Swapping

```
∀ → ◉ [◔:◑ ◑:◔]
```

Swap red and green channels.

```
∀ → ◉ [◔:◕ ◕:◔]
```

Swap red and blue.

5.4 Channel Mixing

```
∀ → ◉ [◔:(◔ + ◑ + ◕) / 3]
```

Red becomes average of all channels (grayscale).

```
∀ → ◉ [◔:◔ × 0.5 + ◑ × 0.5]
```

Red becomes mix of red and green.

---

6. POSITION-BASED TRANSFORMATIONS

6.1 Gradients

```
∀ → ◉ [◔:X / W × 255]
```

Horizontal red gradient (dark to light left to right).

```
∀ → ◉ [◑:Y / H × 255]
```

Vertical green gradient (dark to light top to bottom).

```
∀ → ◉ [◕:(X / W + Y / H) / 2 × 255]
```

Diagonal blue gradient.

6.2 Patterns

```
[X % 50 < 25] → ◉ [◔:255]
[Y % 50 < 25] → ◉ [◑:255]
```

Stripes: red vertical stripes, green horizontal stripes.

```
[(X / 10) % 2 = 0 AND (Y / 10) % 2 = 0] → ◉ [◔:255]
[(X / 10) % 2 = 1 AND (Y / 10) % 2 = 1] → ◉ [◔:255]
```

Checkerboard pattern.

6.3 Radial Effects

```
dx = X - W/2
dy = Y - H/2
dist = √(dx×dx + dy×dy)
maxDist = √((W/2)² + (H/2)²)

∀ → ◉ [◔:255 × (1 - dist / maxDist)]
```

Radial gradient from center.

---

7. NEIGHBORHOOD OPERATIONS

7.1 Adjacent Pixels

```
◉.N    // pixel above (X, Y-1)
◉.S    // pixel below (X, Y+1)
◉.E    // pixel right (X+1, Y)
◉.W    // pixel left (X-1, Y)
◉.NW   // pixel above-left (X-1, Y-1)
◉.NE   // pixel above-right (X+1, Y-1)
◉.SW   // pixel below-left (X-1, Y+1)
◉.SE   // pixel below-right (X+1, Y+1)
```

7.2 Edge Detection

```
∀ → ◉ [◔:|◔ - ◉.N.◔| × 5]
```

Horizontal edge detection.

```
∀ → ◉ [◔:|◔ - ◉.E.◔| × 5]
```

Vertical edge detection.

7.3 Blur

```
∀ → ◉ [
    ◔:(◔ + ◉.N.◔ + ◉.S.◔ + ◉.E.◔ + ◉.W.◔) / 5
]
```

Simple 5-pixel blur.

```
∀ → ◉ [
    ◔:(◔ + ◉.N.◔ + ◉.S.◔ + ◉.E.◔ + ◉.W.◔ + ◉.NW.◔ + ◉.NE.◔ + ◉.SW.◔ + ◉.SE.◔) / 9
]
```

3×3 box blur.

---

8. CHAINED COMMANDS

8.1 Sequential Transformation

```
∀ → ◉ [◔:◔ × 1.5]
∀ → ◉ [◑:◑ × 0.8]
∀ → ◉ [◕:◕ × 0.5]
```

First brighten red, then darken green, then darken blue.

8.2 Conditional Chains

```
[◔ > 200] → ◉ [◔:255 ◑:0]
[◑ > 200] → ◉ [◔:0 ◑:255]
[◕ > 200] → ◉ [◔:0 ◕:255]
```

Pixels with dominant channels get colored accordingly.

---

9. IMAGE-LEVEL OPERATIONS

9.1 Image Statistics

```
▧.◔.avg    // average red value across image
▧.◔.min    // minimum red value
▧.◔.max    // maximum red value
▧.◔.sum    // sum of all red values
```

9.2 Normalization

```
maxR = ▧.◔.max
minR = ▧.◔.min

∀ → ◉ [◔:(◔ - minR) / (maxR - minR) × 255]
```

Stretch red channel to full range.

9.3 Histogram Operations

```
∀ → ◉ [◔:▧.◔.equalize(◔)]
```

Histogram equalization on red channel.

---

10. LAYERS AND BLENDING

10.1 Layer Declaration

```
▦ background {
    source = "sky.png"
}

▦ foreground {
    source = "bird.png"
}
```

10.2 Layer Composition

```
▧ composite = background ⊕_over foreground
```

Foreground over background with alpha.

10.3 Blend Modes

```
⊕_normal     // standard alpha blending
⊕_multiply   // multiply channels
⊕_screen     // screen blend
⊕_overlay    // overlay blend
⊕_darken     // darker pixel wins
⊕_lighten    // lighter pixel wins
⊕_difference // absolute difference
```

---

11. MASKS AND SELECTIONS

11.1 Mask Declaration

```
▥ mask {
    source = "mask.png"
    // white = selected, black = not selected
}
```

11.2 Applying Masks

```
[mask.◔ > 128] → ◉ [◔:255]
```

Only pixels where mask is bright become red.

11.3 Selection Areas

```
▤ selection = [X > 500 AND X < 1000 AND Y > 300 AND Y < 600]
```

Define a rectangular selection.

```
[selection] → ◉ [◔:255 ◑:0 ◕:0]
```

Apply only to selected pixels.

---

12. ITERATIONS

12.1 Repeat Blocks

```
↻ 5 {
    ∀ → ◉ [◔:◔ × 0.9]
}
```

Darken image 5 times by 10% each time.

12.2 Conditional Iteration

```
↻ [▧.◔.avg > 128] {
    ∀ → ◉ [◔:◔ × 0.95]
}
```

Keep darkening until average red below 128.

---

13. EXAMPLES

13.1 Sepia Tone

```
∀ → ◉ [
    ◔:◔ × 0.393 + ◑ × 0.769 + ◕ × 0.189
    ◑:◔ × 0.349 + ◑ × 0.686 + ◕ × 0.168
    ◕:◔ × 0.272 + ◑ × 0.534 + ◕ × 0.131
]
```

13.2 Vignette Effect

```
dx = X - W/2
dy = Y - H/2
dist = √(dx×dx + dy×dy) / (W/2)

∀ → ◉ [
    ◔:◔ × (1 - dist × 0.5)
    ◑:◑ × (1 - dist × 0.5)
    ◕:◕ × (1 - dist × 0.5)
]
```

13.3 Pixel Sorting

```
[◔ > 128] → ◉ [◔:255]
[◔ ≤ 128] → ◉ [◔:0]
```

Posterize red channel.

13.4 Color Inversion

```
∀ → ◉ [
    ◔:255 - ◔
    ◑:255 - ◑
    ◕:255 - ◕
]
```

13.5 Thermal Camera Effect

```
temp = (◔ + ◑ + ◕) / 3

[temp < 85] → ◉ [◔:0 ◑:0 ◕:255]      // cold = blue
[temp ≥ 85 AND temp < 170] → ◉ [◔:0 ◑:255 ◕:0]  // medium = green
[temp ≥ 170] → ◉ [◔:255 ◑:0 ◕:0]      // hot = red
```

13.6 Checkerboard Generator

```
▧ checkerboard {
    800 × 600
    
    [((X/50) + (Y/50)) % 2 = 0] → ◉ [◔:0 ◑:0 ◕:0]
    [((X/50) + (Y/50)) % 2 = 1] → ◉ [◔:255 ◑:255 ◕:255]
}
```

13.7 Glitch Effect

```
↻ 10 {
    [X % 10 = 0] → ◉ [
        ◔:▧.◉(X+1, Y).◔
        ◑:▧.◉(X+1, Y).◑
        ◕:▧.◉(X+1, Y).◕
    ]
}
```

Shift every 10th column right by 1 pixel, repeated.

---

14. FILE OPERATIONS

14.1 Load Image

```
▧ input ← "photo.jpg"
```

14.2 Save Image

```
▧ output → "result.png"
```

14.3 Complete Program

```
▧ photo ← "vacation.jpg"

∀ → ◉ [
    ◔:◔ × 1.2
    ◑:◑ × 1.1
    ◕:◕ × 0.9
]

[X < 200] → ◉ [◔:255 ◑:0 ◕:0 ◌:128]

▧ result → "edited.png"
```

---

15. GRAMMAR SUMMARY

```
<program>     ::= <command>*
<command>     ::= <target> "→" <assignment>
<target>      ::= "∀" | "[" <condition> "]" | <pixel-ref>
<condition>   ::= <expr> ("AND" | "OR") <condition> | "(" <condition> ")"
<expr>        ::= <term> (("+" | "-" | "×" | "/" | "=" | ">" | "<") <term>)*
<term>        ::= <number> | <channel> | <pixel-ref> "." <channel> | "(" <expr> ")"
<assignment>  ::= "◉" "[" <channel-assign>* "]"
<channel-assign> ::= <channel> ":" <expr>
<channel>     ::= "◔" | "◑" | "◕" | "◌"
<pixel-ref>   ::= "▧" "." "◉" "(" <expr> "," <expr> ")" | "◉" "." ("N"|"S"|"E"|"W"|"NW"|"NE"|"SW"|"SE")
```

---

16. PHILOSOPHY

Chroma believes:

1. Every pixel is equal — The same rules apply to all, unless specified otherwise.
2. Position is identity — A pixel is defined by where it lives.
3. Color is destiny — Channel values determine what a pixel becomes.
4. Transparency is honesty — Alpha channels reveal what lies beneath.
5. The image knows itself — Statistics and relationships are built-in.
6. No hidden states — What you see is what you get.
7. Parallel by nature — All pixels transform simultaneously.

---

17. CONCLUSION

Chroma is not a programming language.

It is a declaration of pixel rights.

Every pixel in every image everywhere
Shall be addressed directly
Shall be transformed precisely
Shall answer to your command

You speak. Pixels obey.

---

EOF — CHROMA v1.0 Specification
Control every pixel. Everywhere. At once.