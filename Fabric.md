FABRIC — Language Specification v1.0

3D Entity Creation Through Code

---

0. PREFACE

Fabric is not a 3D modeling tool.
Fabric is not a mesh editor.
Fabric is form woven from symbols.

Every line is a vertex.
Every symbol is an edge.
Every character is a face.

You don't click and drag.
You weave.

---

1. CORE SYMBOLS

1.1 Vertex Glyphs

```
∴   = point / vertex
∵   = anchor / pivot
⁘   = corner
⁙   = intersection
◉   = center
◎   = origin
```

1.2 Edge Glyphs

```
―   = horizontal edge
│   = vertical edge
╱   = diagonal up-right
╲   = diagonal down-right
━   = thick edge
┃   = thick vertical
╳   = crossing edges
╋   = connected edges
```

1.3 Face Glyphs

```
△   = triangle face
□   = quad face
◊   = diamond face
○   = circle face
⌂   = custom face
```

1.4 Transform Glyphs

```
↗   = move/translate
⌖   = position
⌗   = scale/enlarge
⌬   = rotate
⌭   = twist
⌮   = stretch
⌯   = squash
```

1.5 Connection Glyphs

```
⚯   = join vertices
⚮   = split vertices
⚬   = connect
⚭   = merge
⨥   = extrude
⨦   = inset
```

---

2. VERTEX DECLARATION

2.1 Single Vertex

```
∴ A
```

A single vertex named "A" at default position (0,0,0).

```
∴ A @ 1 2 3
```

Vertex A at position (1,2,3).

```
∴ A @ 5 0 -2
```

Vertex A at (5,0,-2).

2.2 Multiple Vertices

```
∴ A B C
```

Three vertices: A, B, C at default positions.

```
∴ A @ 0 0 0
∴ B @ 1 0 0
∴ C @ 0 1 0
```

Three vertices at specific positions.

2.3 Named Vertices

```
∴ topLeft @ -1 1 0
∴ topRight @ 1 1 0
∴ bottomLeft @ -1 -1 0
∴ bottomRight @ 1 -1 0
```

Four corner vertices named.

---

3. EDGE DECLARATION

3.1 Basic Edges

```
A ― B
```

Edge between vertex A and vertex B (horizontal).

```
B │ C
```

Edge between vertex B and vertex C (vertical).

```
C ╱ D
```

Edge between vertex C and vertex D (diagonal up-right).

3.2 Multiple Edges

```
A ― B ― C
```

Two edges: A-B and B-C.

```
A ― B
A │ C
B ╱ C
```

Three edges forming a triangle.

3.3 Edge Properties

```
A ― B thick
```

Edge with thickness.

```
A ― B dashed
```

Dashed edge.

```
A ― B hidden
```

Invisible edge (for structure only).

---

4. FACE DECLARATION

4.1 Triangle Face

```
△ A B C
```

Triangle face using vertices A, B, C.

4.2 Quad Face

```
□ A B C D
```

Quad face using vertices A, B, C, D in order.

4.3 Polygon Face

```
⌂ A B C D E
```

Pentagon face using five vertices.

4.4 Face Properties

```
□ A B C D red
```

Quad face with red color.

```
△ A B C doubleSided
```

Triangle visible from both sides.

```
□ A B C D smooth
```

Smooth shading on quad.

---

5. TRANSFORMATIONS

5.1 Translation

```
A ↗ 2 0 0
```

Move vertex A 2 units in X direction.

```
B ↗ @ 5 5 5
```

Move vertex B to absolute position (5,5,5).

```
□ A B C D ↗ 3 2 1
```

Move entire face.

5.2 Rotation

```
A ⌬ 90 X
```

Rotate vertex A 90 degrees around X axis.

```
□ A B C D ⌬ 45 Y
```

Rotate face 45 degrees around Y axis.

```
entity ⌬ 180 Z
```

Rotate entire entity 180 degrees around Z axis.

5.3 Scale

```
A ⌗ 2
```

Scale vertex A by factor 2.

```
□ A B C D ⌗ 1.5 2 1
```

Scale face: X 1.5, Y 2, Z 1.

5.4 Distortion

```
A ⌯ 0.5 Z
```

Squash vertex A in Z direction.

```
□ A B C D ⌮ 2 X
```

Stretch face 2 times in X direction.

---

6. ENTITY DECLARATION

6.1 Simple Entity

```
entity Cube {
    ∴ A @ -1 -1 -1
    ∴ B @ 1 -1 -1
    ∴ C @ 1 1 -1
    ∴ D @ -1 1 -1
    ∴ E @ -1 -1 1
    ∴ F @ 1 -1 1
    ∴ G @ 1 1 1
    ∴ H @ -1 1 1
    
    □ A B C D  // front
    □ E F G H  // back
    □ A B F E  // bottom
    □ D C G H  // top
    □ A D H E  // left
    □ B C G F  // right
}
```

6.2 Named Entity

```
entity Pyramid @ 0 0 0 {
    ∴ base1 @ -1 0 -1
    ∴ base2 @ 1 0 -1
    ∴ base3 @ 1 0 1
    ∴ base4 @ -1 0 1
    ∴ apex @ 0 1 0
    
    △ base1 base2 apex
    △ base2 base3 apex
    △ base3 base4 apex
    △ base4 base1 apex
    □ base1 base2 base3 base4
}
```

6.3 Entity Instancing

```
entity Cube → box1
entity Cube → box2 @ 5 0 0
entity Cube → box3 ⌗ 0.5
```

---

7. GROUPS AND HIERARCHY

7.1 Group Declaration

```
group {
    ∴ A @ 0 0 0
    ∴ B @ 1 0 0
    ∴ C @ 0 1 0
    △ A B C
}
```

7.2 Named Group

```
group Triangle {
    ∴ v1 @ -1 0 0
    ∴ v2 @ 1 0 0
    ∴ v3 @ 0 1 0
    △ v1 v2 v3
}
```

7.3 Nested Groups

```
group House {
    group Base {
        ∴ a @ -2 0 -2
        ∴ b @ 2 0 -2
        ∴ c @ 2 0 2
        ∴ d @ -2 0 2
        □ a b c d
    }
    
    group Roof {
        ∴ e @ -2 2 -2
        ∴ f @ 2 2 -2
        ∴ g @ -2 2 2
        ∴ h @ 2 2 2
        ∴ peak @ 0 3 0
        
        △ e f peak
        △ f h peak
        △ h g peak
        △ g e peak
    }
}
```

---

8. MATERIALS AND COLORS

8.1 Color Assignment

```
□ A B C D #ff0000
```

Red quad.

```
△ A B C #00ff00
```

Green triangle.

```
entity Cube red
```

Entire cube red.

8.2 Material Properties

```
□ A B C D red rough 0.7
```

Red with roughness 0.7.

```
△ A B C blue metal 0.9
```

Blue with metallic 0.9.

```
entity Sphere white smooth
```

White with smooth shading.

8.3 Texture Mapping

```
□ A B C D texture "brick.png"
```

Apply brick texture.

```
□ A B C D uv 0 0 1 1
```

Manual UV mapping.

---

9. EXTRUSION AND COMPLEX OPERATIONS

9.1 Extrude

```
□ A B C D ⨥ 2
```

Extrude face 2 units outward.

```
□ A B C D ⨥ 1.5 X
```

Extrude in X direction.

9.2 Inset

```
□ A B C D ⨦ 0.2
```

Inset face by 0.2 units.

9.3 Merge

```
entity A ⚭ entity B
```

Merge two entities.

```
vertex A ⚭ vertex B
```

Merge two vertices.

---

10. MODIFIERS

10.1 Subdivide

```
□ A B C D subdivide 2
```

Subdivide face into 4 faces.

10.2 Bevel

```
A ― B bevel 0.1
```

Bevel edge by 0.1.

10.3 Smooth

```
entity Sphere smooth 3
```

Apply subdivision smoothing 3 times.

10.4 Boolean

```
entity A ∪ entity B
```

Union of A and B.

```
entity A ∩ entity B
```

Intersection of A and B.

```
entity A ∖ entity B
```

Subtract B from A.

---

11. COMPLETE EXAMPLE

11.1 Simple Table

```
entity Table @ 0 0 0 {
    // Legs
    ∴ leg1a @ -1 0 -1
    ∴ leg1b @ -1 -0.5 -1
    ∴ leg1c @ -1 0 -1
    ∴ leg1d @ -1 -0.5 -1
    
    ∴ leg2a @ 1 0 -1
    ∴ leg2b @ 1 -0.5 -1
    ∴ leg3a @ 1 0 1
    ∴ leg3b @ 1 -0.5 1
    ∴ leg4a @ -1 0 1
    ∴ leg4b @ -1 -0.5 1
    
    // Table top
    ∴ top1 @ -1.5 0.5 -1.5
    ∴ top2 @ 1.5 0.5 -1.5
    ∴ top3 @ 1.5 0.5 1.5
    ∴ top4 @ -1.5 0.5 1.5
    
    // Leg extrusions
    leg1a ⨥ -0.5
    leg2a ⨥ -0.5
    leg3a ⨥ -0.5
    leg4a ⨥ -0.5
    
    // Table top face
    □ top1 top2 top3 top4 brown
}
```

---

12. ANIMATION WITH FABRIC

12.1 Vertex Animation

```
∴ A ↗ sin(time) 0 0
```

Vertex A oscillates in X.

12.2 Entity Animation

```
entity Cube ⌬ time Y
```

Cube rotates continuously around Y.

12.3 Morphing

```
entity Cube → entity Sphere over 2 seconds
```

Morph from cube to sphere.

---

13. GRAMMAR SUMMARY

```
<program>       ::= <declaration>*

<declaration>   ::= <vertex> | <edge> | <face> | <entity> | <group>

<vertex>        ::= "∴" <name> [ "@" <number> <number> <number> ]

<edge>          ::= <name> ("―" | "│" | "╱" | "╲") <name> [ <property> ]

<face>          ::= ("△" | "□" | "◊" | "○" | "⌂") <name>+ [ <property> ]

<entity>        ::= "entity" <name> [ "@" <number> <number> <number> ] "{" <declaration>* "}"

<group>         ::= "group" [ <name> ] "{" <declaration>* "}"

<property>      ::= <color> | "thick" | "dashed" | "hidden" | "smooth" | "doubleSided" | "rough" <number> | "metal" <number>

<color>         ::= "#" <hex><hex><hex><hex><hex><hex>
```

---

14. PHILOSOPHY

Fabric believes:

1. Form is vertices — Everything starts with points.
2. Structure is edges — Points connect to become lines.
3. Surface is faces — Lines enclose to become shapes.
4. Objects are entities — Shapes combine to become things.
5. Hierarchy is groups — Things nest to become complex.
6. Transformation is motion — Things move to become alive.

---

15. CONCLUSION

Fabric is not a 3D modeling language.

It is geometry woven from thought.

Every ∴ is a point in space.
Every ― is a connection.
Every □ is a surface.
Every entity is a creation.

You weave. Forms appear.

---

EOF — FABRIC v1.0 Specification
Weave geometry from symbols.