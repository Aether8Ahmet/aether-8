SPARK — Language Specification v1.0

Animation Through Code

---

0. PREFACE

Spark is not an animation tool.
Spark is not a keyframe editor.
Spark is motion captured in symbols.

Every line is a movement.
Every symbol is a frame.
Every character is an action.

You don't animate with sliders.
You animate with glyphs.

You create. You name. You move. You shape.

---

1. COORDINATE SYSTEM

1.1 Basic Coordinates

```
x = horizontal position (0 = left)
y = vertical position (0 = top)
z = depth position
```

1.2 Coordinate Notation

```
@ x y         = position (x, y)
@ x y z       = position (x, y, z)
@ (x, y)      = position as tuple
@center       = center of canvas
@mouse        = current mouse position
```

1.3 Examples

```
● @ 100 200
```

Ball at x=100, y=200.

```
▲ @ 400 300
```

Triangle at x=400, y=300.

---

2. OBJECTS AND POSITIONS

2.1 Object Declaration

```
● name = @ 100 200
```

A ball named "name" at position (100, 200).

```
▲ logo = @ 400 300
```

A triangle named "logo" at position (400, 300).

2.2 Named Objects

```
● ball1 = @ 50 50
● ball2 = @ 150 50
● ball3 = @ 250 50
```

Three balls at different positions.

2.3 Object Access

```
ball1.x = 100
ball1.y = 200
ball1.pos = @ 300 400
```

---

3. MOVEMENT PATHS

3.1 Straight Line Movement

```
ball1 → @ 100 75
```

Ball moves in straight line from current position to (100, 75).

```
ball2 → @ 75 100 in 2 seconds
```

Ball moves to (75, 100) over 2 seconds, straight line.

3.2 Path Movement

```
ball3 → @ 50 50 → @ 100 100 → @ 150 50
```

Ball moves through three points in straight lines between each.

---

4. PATH SHAPING

4.1 Curve Modifiers

```
∼   = smooth curve
⌒   = arc / rounded path
⌓   = concave arc
⊔   = convex arc
∿   = wavy path
◠   = upward curve
◡   = downward curve
⎛   = curved start
⎝   = curved end
```

4.2 Curved Movement

```
ball1 → @ 100 75 ∼
```

Ball moves to (100, 75) following a smooth curve, not straight line.

```
ball2 → @ 75 100 ⌒
```

Ball moves to (75, 100) following an arced path.

4.3 Control Points

```
ball3 → @ 100 75 ∼ @ 50 25
```

Ball moves to (100, 75) with curve passing near (50, 25).

```
ball4 → @ 100 75 ⌒ @ 75 50 @ 125 50
```

Ball moves to (100, 75) with arc defined by two control points.

---

5. BEZIER CURVES

5.1 Quadratic Bezier

```
ball1 → @ 100 75 ⤴ @ 50 25
```

Quadratic Bezier: start → control point → end.

Start = current position
Control = (50, 25)
End = (100, 75)

5.2 Cubic Bezier

```
ball2 → @ 100 75 ⤵ @ 25 25 @ 75 50
```

Cubic Bezier: start → control1 → control2 → end.

Start = current position
Control1 = (25, 25)
Control2 = (75, 50)
End = (100, 75)

5.3 Multiple Beziers

```
ball3 → @ 50 50 ⤴ @ 75 25 | → @ 100 75 ⤴ @ 125 100 | → @ 150 50 ⤵ @ 140 60 @ 160 40
```

Ball follows a path of connected Bezier curves.

---

6. ARC MOVEMENT

6.1 Circular Arc

```
ball1 → @ 100 75 ⌒ radius 50
```

Ball moves to (100, 75) following a circular arc with radius 50.

6.2 Arc Direction

```
ball2 → @ 100 75 ⌒ left
```

Arc curves to the left.

```
ball3 → @ 100 75 ⌒ right
```

Arc curves to the right.

```
ball4 → @ 100 75 ⌒ up
```

Arc curves upward.

```
ball5 → @ 100 75 ⌒ down
```

Arc curves downward.

6.3 Arc Angle

```
ball6 → @ 100 75 ⌒ angle 90
```

Arc covers 90 degrees of a circle.

```
ball7 → @ 100 75 ⌒ angle 180 radius 30
```

Arc covers 180 degrees with radius 30.

---

7. WAVE MOVEMENT

7.1 Sine Wave

```
ball1 → @ 100 75 ∿ amplitude 20 frequency 3
```

Ball moves to (100, 75) with sine wave oscillation.

Amplitude = wave height
Frequency = waves per distance

7.2 Custom Wave

```
ball2 → @ 100 75 ∿ sin × 2 + noise × 0.5
```

Ball moves with custom wave function.

7.3 Perlin Noise

```
ball3 → @ 100 75 ∿ noise 0.7
```

Ball moves with organic, Perlin noise-based path.

---

8. SPIRAL MOVEMENT

8.1 Spiral Path

```
ball1 → @ 100 75 ⌔ turns 3
```

Ball moves to (100, 75) following a spiral with 3 turns.

8.2 Spiral Radius

```
ball2 → @ 100 75 ⌔ radius 10→30
```

Spiral starting radius 10, ending radius 30.

8.3 Spiral Direction

```
ball3 → @ 100 75 ⌔ clockwise
ball4 → @ 100 75 ⌔ counter
```

---

9. PATH MODIFIERS

9.1 Tension

```
ball1 → @ 100 75 ∼ tension 0.5
```

Tension 0 = straight line, 1 = highly curved.

9.2 Bias

```
ball2 → @ 100 75 ∼ bias 0.3
```

Bias shifts curve toward start (0) or end (1).

9.3 Continuity

```
ball3 → @ 100 75 ∼ continuity 0.8
```

Controls smoothness at control points.

---

10. COMPLETE EXAMPLE

10.1 The Request

"A nesnesi y50 x50 den y75 x100 e gidecek ve hareket düz çizgide değil yuvarlakımsı şekilde gitsin"

10.2 Solution

```
● a = @ 50 50

a → @ 100 75 ⌒
```

That's it.

Ball a moves from (50,50) to (100,75) following an arced path.

10.3 With Control

```
● a = @ 50 50

a → @ 100 75 ⌒ @ 75 25
```

Ball a moves with arc shaped by control point (75,25).

10.4 With Specific Arc

```
● a = @ 50 50

a → @ 100 75 ⌒ radius 40 right
```

Ball a moves with rightward arc of radius 40.

10.5 With Bezier

```
● a = @ 50 50

a → @ 100 75 ⤴ @ 40 60
```

Ball a moves with quadratic Bezier curve.

---

11. PATH VARIABLES

11.1 Store Paths

```
$arcPath = → @ 100 75 ⌒ radius 30
$bezierPath = → @ 200 150 ⤴ @ 150 100 @ 175 125
$wavePath = → @ 300 200 ∿ amplitude 15
```

11.2 Use Stored Paths

```
ball1 $arcPath
ball2 $bezierPath
ball3 $wavePath
```

11.3 Parametric Paths

```
$curvedPath( endX, endY, curve ) = → @ endX endY ∼ curve

ball1 $curvedPath( 100, 75, 0.6 )
ball2 $curvedPath( 200, 150, 0.8 )
```

---

12. PATH COMBINATIONS

12.1 Sequence with Different Curves

```
ball1 → @ 50 50 ⌒ | → @ 100 75 ∼ | → @ 150 50 ∿
```

Ball moves: arc, then smooth curve, then wave.

12.2 Parallel with Different Curves

```
ball1 → @ 100 75 ⌒
ball2 → @ 100 75 ∼
ball3 → @ 100 75 ∿
```

Three balls, same destination, different paths.

---

13. PATH MODIFIER GRAMMAR

```
<movement>      ::= <object> → <destination> [<path-type>] [<params>]

<destination>   ::= @ <x> <y> | @ <x> <y> <z>

<path-type>     ::= ∼ | ⌒ | ⌓ | ⊔ | ∿ | ◠ | ◡ | ⤴ | ⤵ | ⌔

<params>        ::= <param> { <param> }
<param>         ::= radius <num> 
                  | angle <num> 
                  | amplitude <num> 
                  | frequency <num>
                  | tension <num>
                  | bias <num>
                  | @ <x> <y>
                  | left | right | up | down
                  | clockwise | counter
```

---

14. PHILOSOPHY

Spark believes:

1. Movement has shape — Not all paths are straight.
2. Curves have character — Arcs, waves, spirals each feel different.
3. Control points guide — A few points shape the whole path.
4. Parameters tune — Radius, tension, amplitude adjust feel.
5. Paths are reusable — Store, name, reuse your curves.

---

15. EXAMPLE GALLERY

15.1 Butterfly

```
● wing1 = @ 100 100
● wing2 = @ 100 100

wing1 → @ 150 80 ⌒ right & wing2 → @ 150 120 ⌒ left
wing1 → @ 100 100 ⌒ left & wing2 → @ 100 100 ⌒ right
∞
```

15.2 Raindrop

```
● drop = @ 200 0

drop → @ 200 400 ⌓ radius 100
drop ◑ | drop @ 200 0 ◔
∞
```

15.3 Pendulum

```
● bob = @ 400 100

bob → @ 450 200 ⌒ right | → @ 350 200 ⌒ left ∞
```

15.4 Signature

```
● pen = @ 50 200

pen → @ 100 150 ⤴ @ 75 175
pen → @ 150 200 ⤴ @ 125 175
pen → @ 200 150 ⤴ @ 175 175
pen → @ 250 200 ⤴ @ 225 175
pen → @ 300 150 ⤴ @ 275 175
```

---

16. CONCLUSION

Spark is not a programming language.

It is a notation for shaped motion.

Every curve is a feeling.
Every arc is a gesture.
Every path is a story.

From point A to point B,
The way you travel matters.

You choose the path. You shape the motion.

---

EOF — SPARK v1.0 Specification
Not just where. How.