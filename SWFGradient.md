# Gradients

Gradients are a special type of shape fill for SWF shapes.
They create ramps of colors that interpolate between two or more fixed colors.

> グラデーションは SWF シェイプの塗りの特別な型です。
> 2つ以上の固定色の間を補完する色の傾斜を作成します。

Here is an overview of the SWF gradient model:

> SWF グラデーションモデルの概要

- There are two styles of gradient:
    - Linear and Radial. In addition, with the SWF 8 file format,
        a new radial gradient type is added to allow the focal point to be set.

    > 2 種類のスタイルのグラデーション:
    > 線状、放射状のスタイルがあります。
    > SWF 8 ファイルフォーマットでは、焦点を指定できる放射状のグラデーションが追加されました。

- Each gradient has its own transformation matrix, and can be transformed independently of its parent shape.

    > それぞれのグラデーションは変形行列を持ち、親シェイプから独立して変形ができます。

- A gradient can have up to eight control points in SWF 7 file format and previous versions, or up to fifteen control points in SWF 8 and later. Colors are interpolated between the control points to create the color ramp.

    > SWF 7 以前のファイルフォーマットでは、グラデーションに 8 個のコントロールポイントを使うことができます。
    > SWF 8 以降では、 15 個のコントロールポイントを使うことができます。
    > コントロールポイント間の色の傾斜を作成すると、中間色が補間されます。

- Each control point is defined by a ratio and an RGBA color. The ratio determines the position of the control point in the gradient; the RGBA value determines its color.

    > それぞれのコントロールポイントは比率と RGBA 色で定義されます。
    > 比率は、コントロールポイントのグラデーションの位置を指定します。
    > RGBA 色は、その色を指定します。

Following are some examples of SWF gradients (from left to right):

> 次に、いくつかの SWF グラデーションのサンプルを挙げます (左から右へのグラデーション)。

- A simple white-to-black linear gradient.

    > 白から黒への単純な線形グラデーション

- A simple white-to-black radial gradient.

    > 白から黒への単純な放射状グラデーション

- A “rainbow” gradient consisting of seven control points; red, yellow, green, cyan, blue, purple, and red.

    > 虹のグラデーション
    >
    > 7 個のコントロールポイントを使用しています。(赤・黄・緑・水色・青・紫・赤)

- A three-point gradient, where the end points are opaque and the center point is transparent. The result is a gradient in the alpha-channel that allows the diamond shape in the background to show through.

    > 3 点のグラデーション
    >
    > 両端の点は不透明で、真ん中の点は透明になっています。
    > グラデーションにアルファチャネルを使用し、背景にひし形の図形を表示しています。


![](http://gyazo.com/0d9ac94bf0d2ff9a3e7567b7f2702dd3.png)

## Gradient transformations

All gradients are defined in a standard space called the gradient square. The gradient square is centered at (0,0), and extends from (-16384,-16384) to (16384,16384).

Each gradient is mapped from the gradient square to the display surface using a standard transformation matrix. This matrix is stored in the FILLSTYLE structure.

Example: In the following diagram a linear gradient is mapped onto a circle 4096 units in diameter, and centered at (2048,2048).

![](http://gyazo.com/ed72b00d1e84f18b1a1f0f4b734e39a7.png)


The 2x3 MATRIX required for this mapping is:

```
|    0.125    0.000  |
|    0.000    0.125  |
| 2048.000 2048.000  |
```

The gradient is scaled to one-eighth of its original size (32768 / 4096 = 8), and translated to (2048, 2048).

## Gradient control points

The position of a control point in the gradient is determined by a ratio value between 0 and 255. For a linear gradient, a ratio of zero maps to the left side of the gradient square, and a ratio of 255 maps to the right side. For a radial gradient, a ratio of zero maps to the center point of the gradient square, and a ratio of 255 maps to the largest circle that fits inside the gradient square.
The color of a control point is determined by an RGBA value. An alpha value of zero means the gradient is completely transparent at this point. An alpha value of 255 means the gradient is completely opaque at this point.
Control points are sorted by ratio, with the smallest ratio first.

## Gradient structures

The gradient structures are part of the FILLSTYLE structure.

### GRADIENT
SWF 8 and later supports up to 15 gradient control points, spread modes and a new interpolation type.
Note that for the DefineShape, DefineShape2 or DefineShape3 tags, the SpreadMode and InterpolationMode fields must be 0, and the NumGradients field cannot exceed 8.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| SpreadMode                | UB[2]             | 1+  | 0 = Pad mode; 1 = Reflect mode; 2 = Repeat mode; 3 = Reserved |
| InterpolationMode         | UB[2]             | 1+  | 0 = Normal RGB mode interpolation; 1 = Linear RGB mode interpolation; 2 and 3 = Reserved |
| NumGradients              | UB[4]             | 1+  | 1 to 15 |
| GradientRecords           | GRADRECORD[nGrads] | 1+ | Gradient records (see following) |

### FOCALGRADIENT

A FOCALGRADIENT must be declared in DefineShape4—not DefineShape, DefineShape2 or DefineShape3.

The value range is from -1.0 to 1.0, where -1.0 means the focal point is close to the left border of the radial gradient circle, 0.0 means that the focal point is in the center of the radial gradient circle, and 1.0 means that the focal point is close to the right border of the radial gradient circle.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| SpreadMode                | UB[2]             | 1+  | 0 = Pad mode; 1 = Reflect mode; 2 = Repeat mode; 3 = Reserved |
| InterpolationMode         | UB[2]             | 1+  | 0 = Normal RGB mode interpolation; 1 = Linear RGB mode interpolation; 2 and 3 = Reserved |
| NumGradients              | UB[4]             | 1+  | 1 to 15 |
| GradientRecords           | GRADRECORD[nGrads] | 1+ | Gradient records (see following) |
| FocalPoint                | FIXED8            | 1+  | Focal point location |

### GRADRECORD

The GRADRECORD defines a gradient control point:

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Ratio                     | UI8               | 1+  | Ratio value |
| Color                     | RGB (Shape1 or Shape2) RGBA (Shape3) | 1+ | Color of gradient |

