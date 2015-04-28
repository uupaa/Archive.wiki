# Shape Morphing

Shape morphing is the metamorphosis of one shape into another over time.
The SWF file format specification supports a flexible morphing model,
which allows a number of shape attributes to vary during the morph.
The SWF file format defines only the start and end states of the morph.
Adobe Flash Player is responsible for interpolating between the endpoints and generating the ‘in-between’ states.

The following shape attributes can be varied during the morph:

- The position of each edge in the shape.
- The color and thickness of the outline.
- The fill color of the shape (if filled with a color).
- The bitmap transform (if filled with a bitmap).
- The gradient transform (if filled with a gradient).
- The color and position of each point in the gradient (if filled with a gradient).

The following restrictions apply to morphing:

- The start and end shapes must have the same number of edges.
- The start and end shapes must have the same type of fill (that is, solid, gradient or bitmap).
- The style change records must be the same for the start and end shapes.
- If filled with a bitmap, both shapes must be filled with the same bitmap.
- If filled with a gradient, both gradients must have the same number of color points.

The following illustration shows a morph from a blue rectangle to a red quadrilateral over five frames.
The green outlines represent the ‘in-between’ shapes of the morph sequence.
Both shapes have the same number of points, and the same type of fill,
namely a solid fill. Besides changing shape,
the shape also gradually changes color from blue to red.

![](http://gyazo.com/9375b0b82ca39f0855f16a4b63cec54e.png)

There are two tags involved in defining and playing a morph sequence:

- DefineMorphShape
- PlaceObject2

DefineMorphShape defines the start and end states of the morph.
A morph object does not use previously defined shapes;
it is considered a special type of shape with only one character ID.
DefineMorphShape contains a list of edges for both the start and end shapes.
It also defines the fill and line styles,
as they are at the start and end of the morph sequence.

The PlaceObject 2 tag displays the morph object at some point in time during the morph sequence.
The ratio field controls how far the morph has progressed.
A ratio of zero produces a shape identical to the start condition.
A ratio of 65535 produces a shape identical to the end condition.

## DefineMorphShape

The DefineMorphShape tag defines the start and end states of a morph sequence.
A morph object should be displayed with the PlaceObject2 tag,
where the ratio field specifies how far the morph has progressed.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 3+  | TagType = 46 |
| CharacterId               | UI16              | 3+  | ID for this character |
| StartBounds               | RECT              | 3+  | Bounds of the start shape |
| EndBounds                 | RECT              | 3+  | Bounds of the end shape |
| Offset                    | UI32              | 3+  | Indicates offset to EndEdges |
| MorphFillStyles           | MORPHFILLSTYLEARRAY | 3+ | Fill style information is stored in the same manner as for a standard shape; however, each fill consists of interleaved information based on a single style type to accommodate morphing. |
| MorphLineStyles           | MORPHLINESTYLEARRAY | 3+ | Line style information is stored in the same manner as for a standard shape; however, each line consists of interleaved information based on a single style type to accommodate morphing. |
| StartEdges                | SHAPE             | 3+  | Contains the set of edges and the style bits that indicate style changes (for example, MoveTo, FillStyle, and LineStyle). Number of edges must equal the number of edges in EndEdges. |
| EndEdges                  | SHAPE             | 3+  | Contains only the set of edges, with no style information. Number of edges must equal the number of edges in StartEdges. |

- StartBounds This defines the bounding-box of the shape at the start of the morph.
- EndBounds - This defines the bounding-box at the end of the morph.
- MorphFillStyles This contains an array of interleaved fill styles for the start and end shapes. The fill style for the start shape is followed by the corresponding fill style for the end shape.
- MorphLineStyles - This contains an array of interleaved line styles.
- StartEdges - This array specifies the edges for the start shape, and the style change records for both shapes. Because the StyleChangeRecords must be the same for the start and end shapes, they are defined only in the StartEdges array.
- EndEdges - This array specifies the edges for the end shape, and contains no style change records. The number of edges specified in StartEdges must equal the number of edges in EndEdges.

Strictly speaking, MoveTo records fall into the category of StyleChangeRecords; however, they should be included in both the StartEdges and EndEdges arrays.

It is possible for an edge to change type over the course of a morph sequence.
A straight edge can become a curved edge and vice versa. In this case,
think of both edges as curved.
A straight edge can be easily represented as a curve,
by placing the off-curve (control) point at the midpoint of the straight edge,
and the on-curve (anchor) point at the end of the straight edge.
The calculation is as follows:

```js
CurveControlDelta.x = StraightDelta.x / 2;
CurveControlDelta.y = StraightDelta.y / 2;
CurveAnchorDelta.x  = StraightDelta.x / 2;
CurveAnchorDelta.y  = StraightDelta.y / 2;
```

## DefineMorphShape2

The DefineMorphShape2 tag extends the capabilities of DefineMorphShape by using a new morph line style record in the morph shape.
MORPHLINESTYLE2 allows the use of new types of joins and caps as well as scaling options and the ability to fill the strokes of the morph shape.
DefineMorphShape2 specifies not only the shape bounds but also the edge bounds of the shape.
While the shape bounds are calculated along the outside of the strokes,
the edge bounds are taken from the outside of the edges.
For an example of shape bounds versus edge bounds, see the diagram in DefineShape4.
The new StartEdgeBounds and EndEdgeBounds fields assist Flash Player in accurately determining certain layouts.

In addition, DefineMorphShape2 includes new hinting information,
UsesNonScalingStrokes and UsesScalingStrokes.
These flags assist Flash Player in creating the best possible area for invalidation.

| field                     | type              | SWF   |             |
|---------------------------|-------------------|-------|-------------|
| Header                    | RECORDHEADER      | 8+    | TagType = 84 |
| CharacterId               | UI16              | 8+    | ID for this character |
| StartBounds               | RECT              | 8+    | Bounds of the start shape |
| EndBounds                 | RECT              | 8+    | Bounds of the end shape |
| StartEdgeBounds           | RECT              | 8+    | Bounds of the start shape, excluding strokes |
| EndEdgeBounds             | RECT              | 8+    | Bounds of the end shape, excluding strokes |
| Reserved                  | UB[6]             | 8+    | Must be 0 |
| UsesNonScalingStrokes     | UB[1]             | 8+    | If 1, the shape contains at least one non-scaling stroke. |
| UsesScalingStrokes        | UB[1]             | 8+    | If 1, the shape contains at least one scaling stroke. |
| Offset                    | UI32              | 8+    | Indicates offset to EndEdges |
| MorphFillStyles           | MORPHFILLSTYLEARRAY | 8+  | Fill style information is stored in the same manner as for a standard shape; however, each fill consists of interleaved information based on a single style type to accommodate morphing. |
| MorphLineStyles           | MORPHLINESTYLEARRAY | 8+  | Line style information is stored in the same manner as for a standard shape; however, each line consists of interleaved information based on a single style type to accommodate morphing. |
| StartEdges                | SHAPE             | 8+    | Contains the set of edges and the style bits that indicate style changes (for example, MoveTo, FillStyle, and LineStyle). Number of edges must equal the number of edges in EndEdges. |
| EndEdges                  | SHAPE             | 8+    | Contains only the set of edges, with no style information. Number of edges must equal the number of edges in StartEdges. |

## Morph fill styles

### MORPHFILLSTYLEARRAY

A morph fill style array enumerates a number of fill styles.

| field                     | type              | SWF   |             |
|---------------------------|-------------------|-------|-------------|
| FillStyleCount            | Count = UI8       | ?     | Count of fill styles. |
| FillStyleCountExtended    | If Count = 0xFF UI16 | ?  | Extended count of fill styles. |
| FillStyles                | MORPHFILLSTYLE[count] | ? | Array of fill styles. |

### MORPHFILLSTYLE

A fill style represents how a closed shape is filled in.

| field                     | type              | SWF   |             |
|---------------------------|-------------------|-------|-------------|
| [FillStyleType](#fillstyletype)         | UI8               |       | Type of fill style |
| StartColor                | If type = 0x00, RGBA |    | Solid fill color with opacity information for start shape. |
| EndColor                  | If type = 0x00, RGBA |    | Solid fill color with opacity information for end shape. |
| StartGradientMatrix       | If type = 0x10 or 0x12, MATRIX | | Matrix for gradient fill for start shape. |
| EndGradientMatrix         | If type = 0x10 or 0x12, MATRIX | | Matrix for gradient fill for end shape. |
| Gradient                  | If type = 0x10 or 0x12, MORPHGRADIENT | | Gradient fill. |
| BitmapId                  | If type = 0x40, 0x41, 0x42 or 0x43, UI16 | | ID of bitmap character for fill. |
| StartBitmapMatrix         | If type = 0x40, 0x41, 0x42 or 0x43, MATRIX | | Matrix for bitmap fill for start shape. |
| EndBitmapMatrix           | If type = 0x40, 0x41, 0x42 or 0x43, MATRIX | | Matrix for bitmap fill for end shape. |

### FillStyleType

| FillStyleType |             |
|---------------|-------------|
| 0x00          | solid fill  |
| 0x10          | linear gradient fill |
| 0x12          | radial gradient fill |
| 0x13          | focal radial gradient fill (SWF 8 file format and later only) |
| 0x40          | repeating bitmap |
| 0x41          | clipped bitmap fill |
| 0x42          | non-smoothed repeating bitmap 0x43 = non-smoothed clipped bitmap |

## Morph gradient values

Morph gradient values control gradient information for a fill style.

### MORPHGRADIENT

The format of gradient information is described in the following table:

| field                     | type              | SWF   |             |
|---------------------------|-------------------|-------|-------------|
| NumGradients              | UI8               |       | 1 to 8.     |
| GradientRecords           | MORPHGRADRECORD [NumGradients] | | Gradient records (see following). |

### MORPHGRADRECORD

The gradient record format is described in the following table:

| field                     | type              | SWF   |             |
|---------------------------|-------------------|-------|-------------|
| StartRatio                | UI8               |       | Ratio value for start shape. |
| StartColor                | RGBA              |       | Color of gradient for start shape. |
| EndRatio                  | UI8               |       | Ratio value for end shape. |
| EndColor                  | RGBA              |       | Color of gradient for end shape. |

## Morph line styles

A morph line style array enumerates a number of fill styles.

### MORPHLINESTYLEARRAY

The format of a line style array is described in the following table.

| field                     | type              | SWF   |             |
|---------------------------|-------------------|-------|-------------|
| LineStyleCount            | UI8               |       | Count of line styles. |
| LineStyleCountExtended    | If count = 0xFF UI16  |   | Extended count of line styles. |
| LineStyles                | MORPHLINESTYLE[count], (if MorphShape1) MORPHLINESTYLE2[count], (if MorphShape2) | Array of line styles. |

A line style represents a width and color of a line.

### MORPHLINESTYLE

The format of a line style value within the file is described in the following table.

| field                     | type              | SWF   |             |
|---------------------------|-------------------|-------|-------------|
| StartWidth                | UI16              |       | Width of line in start shape in twips. |
| EndWidth                  | UI16              |       | Width of line in end shape in twips. |
| StartColor                | RGBA              |       | Color value including alpha channel information for start shape. |
| EndColor                  | RGBA              |       | Color value including alpha channel information for end shape. |

### MORPHLINESTYLE2

MORPHLINESTYLE2 builds upon the capabilities of the MORPHLINESTYLE record by allowing the use of new types of joins and caps as well as scaling options and the ability to fill morph strokes.
In order to use MORPHLINESTYLE2,
the shape must be defined with DefineMorphShape2—not DefineMorphShape.

While the MORPHLINESTYLE record permits only rounded joins and round caps,
MORPHLINESTYLE2 also supports miter and bevel joins,
and square caps and no caps.
For an illustration of the available joins and caps,
see the diagram in the LINESTYLE2 description.

When using MORPHLINESTYLE for a miter join, a MiterLimitFactor must be specified and is used along with
StartWidth or EndWidth to calculate the maximum miter length:

```js
Max miter length = MORPHLINESTYLE2 MiterLimitFactor * MORPHLINESTYLE2
```

Width

If the miter join exceeds the maximum miter length,
Flash Player will cut off the miter.
Note that MiterLimitFactor is an 8.8 fixed-point value.

MORPHLINESTYLE2 also includes the option for pixel hinting in order to correct blurry vertical or horizontal lines.

| field                     | type              | SWF   |             |
|---------------------------|-------------------|-------|-------------|
| StartWidth                | UI16              |       | Width of line in start shape in twips. |
| EndWidth                  | UI16              |       | Width of line in end shape in twips. |
| StartCapStyle             | UB[2]             |       | Start-cap style:; 0 = Round cap; 1 = No cap; 2 = Square cap |
| JoinStyle                 | UB[2]             |       | Join style:; 0 = Round join; 1 = Bevel join; 2 = Miter join |
| HasFillFlag               | UB[1]             |       | If 1, fill is defined in FillType. If 0, uses StartColor and EndColor fields. |
| NoHScaleFlag              | UB[1]             |       | If 1, stroke thickness will not scale if the object is scaled horizontally. |
| NoVScaleFlag              | UB[1]             |       | If 1, stroke thickness will not scale if the object is scaled vertically. |
| PixelHintingFlag          | UB[1]             |       | If 1, all anchors will be aligned to full pixels. |
| Reserved                  | UB[5]             |       | Must be 0. |
| NoClose                   | UB[1]             |       | If 1, stroke will not be closed if the stroke’s last point matches its first point. Flash Player will apply caps instead of a join. |
| EndCapStyle               | UB[2]             |       | End-cap style: 0 = Round cap; 1 = No cap; 2 = Square cap |
| MiterLimitFactor          | If JoinStyle = 2, UI16 |  | Miter limit factor as an 8.8 fixed-point value. |
| StartColor                | If HasFillFlag = 0, RGBA | | Color value including alpha channel information for start shape. |
| EndColor                  | If HasFillFlag = 0, RGBA | | Color value including alpha channel information for end shape. |
| FillType                  | If HasFillFlag = 1, MORPHFILLSTYLE | | Fill style. |




























