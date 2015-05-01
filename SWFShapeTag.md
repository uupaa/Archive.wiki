# Shape tags

## DefineShape

The DefineShape tag defines a shape for later use by control tags such as PlaceObject.
The ShapeId uniquely identifies this shape as ‘character’ in the Dictionary.
The ShapeBounds field is the rectangle that completely encloses the shape.
The SHAPEWITHSTYLE structure includes all the paths, fill styles and line styles that make up the shape.

> DefineShape tag は、PlaceObject などの制御タグによって後で使用するためにシェイプを定義します。
> ShapeId はユニークなIDです。それはシェイプを character として dictionary に登録するために使用します。
> ShapeBounds field は Shape を完全に囲む矩形を定義します。
> SHAPEWITHSTYLE 構造は、シェイプを構成するために必要な全てのパス, 塗りのスタイル, 線のスタイルを含んでいます。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 1+  | TagType = 2 |
| ShapeId                   | UI16              | 1+  | CharacterID |
| ShapeBounds               | RECT              | 1+  | シェイプの大きさ |
| Shapes                    | SHAPEWITHSTYLE    | 1+  | シェイプ情報 |

## DefineShape2

DefineShape2 extends the capabilities of DefineShape with the ability to support more than 255 styles
in the style list and multiple style lists in a single shape.

> DefineShape2 は DefineShape を拡張したものです。
> 1つのシェイプに255以上のスタイルのリストを持たせられます。
> また、シェイプレコードの途中で新しいスタイルを再定義することもできます。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 2+  | TagType = 22 |
| ShapeId                   | UI16              | 2+  | CharacterID |
| ShapeBounds               | RECT              | 2+  | シェイプの大きさ |
| Shapes                    | SHAPEWITHSTYLE    | 2+  | シェイプ情報 |

## DefineShape3

DefineShape3 extends the capabilities of DefineShape2 by extending
all of the RGB color fields to support RGBA with opacity information.

> DefineShape3 は DefineShape2 を拡張したものです。
> 不透明度を利用可能になっています。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 3+  | TagType = 32 |
| ShapeId                   | UI16              | 3+  | CharacterID |
| ShapeBounds               | RECT              | 3+  | シェイプの大きさ |
| Shapes                    | SHAPEWITHSTYLE    | 3+  | シェイプ情報 |

## DefineShape4

DefineShape4 extends the capabilities of DefineShape3 by using a new line style record in the shape. LINESTYLE2

allows new types of joins and caps as well as scaling options and the ability to fill a stroke.
DefineShape4 specifies not only the shape bounds but also the edge bounds of the shape. While the shape bounds are calculated along the outside of the strokes, the edge bounds are taken from the outside of the edges, as shown in the following diagram. The EdgeBounds field assists Flash Player in accurately determining certain layouts.

![](http://gyazo.com/175cde3a12ffd644cd587be6fa249a04.png)

In addition, DefineShape4 includes new hinting flags UsesNonScalingStrokes and UsesScalingStrokes. These flags assist Flash Player in creating the best possible area for invalidation.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 8+  | TagType = 83 |
| ShapeId                   | UI16              | 8+  | キャラクタ ID |
| ShapeBounds               | RECT              | 8+  | シェイプの大きさ |
| EdgeBounds                | RECT              | 8+  | ストロークを含まないシェイプの大きさ |
| Reserved                  | UB[5]             | 8+  | 常に 0 |
| UsesFillWindingRule       | UB[1]             | 10+ | 1: 塗りの巻きルールを使わない |
| UsesNonScalingStrokes     | UB[1]             | 8+  | 1: シェイプに少なくとも 1 つのスケーリングしないストロークを含む |
| UsesScalingStrokes        | UB[1]             | 8+  | 1: シェイプに少なくとも 1 つのスケーリングするストロークを含む |
| Shapes                    | SHAPEWITHSTYLE    | 8+  | シェイプ情報 |

