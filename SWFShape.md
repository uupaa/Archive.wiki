# Shape

The SWF shape architecture is designed to be compact, flexible and rendered very quickly to the screen.
It is similar to most vector formats in that shapes are defined by a list of edges called a path.
A path may be closed, where the start and end of the path meet to close the figure, or open, where the path forms an open-ended stroke.
A path may contain a mixture of straight edges, curved edges, and ‘pen up and move’ commands.
The latter allows multiple disconnected figures to be described by a single shape structure.

> SWF のシェイプアーキテクチャはコンパクトで柔軟性があり、素早くスクリーンに描画できるようにデザインされています。
> よくあるベクターフォーマットと同じように、シェイプはパスと呼ばれる辺(edge)のリストで定義されます。
> パスは閉じることもできます。パスの開始点と終了点が同じ位置にある場合、その図形は閉じられています。そうでない場合、パスは開いています。
> パスは、直線(straight edges)、曲線(curved edges)、ペンを持ち上げて移動する(move to) コマンドを混ぜて使うことができます。
> ペンを持ち上げて移動するコマンドを使うことで、複数の図形を1つのシェイプ構造に含めることができます。



A fill style defines the appearance of an area enclosed by a path.
Fill styles supported by the SWF file format include a color, a gradient, or a bitmap image.

> 塗りのスタイル(fill style)を使うことで、パスによって閉じられている範囲の見え方を定義することができます。
> SWF では、色・グラデーション・ビットマップ画像による塗りのスタイルが設定できます。


A line style defines the appearance of the outline of a path.
The line style may be a stroke of any thickness and color.

> 線のスタイル(line style)では、パスのアウトラインの見え方を定義します。
> 線のスタイルは、ストロークの太さ(thickness)と色を設定することができます。


Most vector formats allow only one fill and line style per path.
The SWF file format extends this concept by allowing each edge to have its own line and fill style.
This can have unpredictable results when fill styles change in the middle of a path.

> 一般的なベクターフォーマットでは、各パスに1つの塗りと線のスタイルのみを設定できます。
> SWFはこの考え方を拡張し、それぞれの辺(edge)の線と塗りのスタイルを変更できるようにしています。
> これらより、塗りのスタイルがパスの途中で変化した時に驚くべき(予想外の)結果を持つ事ができます。

The Adobe Flash authoring tool also supports two fill styles per edge,
one for each side of the edge: FillStyle0 and FillStyle1.
FillStyle0 should always be used first and then FillStyle1 if the shape is filled on both sides of the edge.

> Flash オーサリングツールでは、辺(edge)ごとの2つの塗りのスタイル(片側ごとに1つずつ) をサポートしています。
> これは FillStyle0 と FillStyle1 と呼ばれています。
> FillStyle0 は常に最初に使われます。FillStyle1 はシェイプが辺の両側を塗る時に使われます。


## Shape overview

A shape is composed of the following elements:

> シェイプは次の要素で構成されています:


- CharacterId—A 16-bit value that uniquely identifies this shape as a ‘character’ in the dictionary.
    The CharacterId can be referred to in control tags such as PlaceObject.
    Characters can be reused and combined with other characters to make more complex shapes.

    > [CharacterId][] は16 ビットの一意な識別子で、[dictionary][]中の[Character][]を指します。
    > CharacterId は制御タグの PlaceObject から参照されます。
    > Character は他のキャラクタの一部として再利用され、より複雑なシェイプを構成することができます。


- Bounding box—The rectangle that completely encloses the shape.

    > Bounding box はシェイプを完全に囲む矩形領域を指します。

- Fill style array—A list of all the fill styles used in a shape.

    > Fill style array はシェイプで使われる塗りのスタイルの配列を指します。

- Line style array—A list of all the line styles used in a shape.

    > Line style array はシェイプで使われる線のスタイルの配列を指します。

- Shape record array はシェイプレコードの配列を指します。
    シェイプレコードは、直線(straight edges)または曲線(curved edges)、スタイルの変更、描画位置の移動を定義します。

    > Shape record array—A list of shape records.
    > Shape records can define straight or curved edges, style changes, or move the drawing position.

Note: Line and fill styles are defined only once and may be used (and reused) by any of the edges in the shape.

> 注: 線と塗りのスタイルは各シェイプにつき1度だけ定義され、辺ごとに利用・再利用されます。

## Shape example

The following example appears to be a collection of shapes, but it can be described with a single DefineShape tag.

> 以下の図形は、複数の図形の集合のようにみえますが、実は1つの DefineShape タグで記述が可能です。

![](http://gyazo.com/f0aef544b1739f04cfb9a46caf86fead.png)

The red circle, red square and green rounded-rectangle are closed paths.
The curved line is an open path.
The red square consists of all straight edges,
the red circle consists of all curved edges,
while the rounded rectangle has curved edges interspersed with straight edges.

> 赤い円、赤い四角形、緑の角丸四角形は閉じているパスです。
> カーブのついた線は開いたパスです。
> 赤い四角形は全て直線で出来ています。
> 赤い円は全て曲線でできています。
> 一方で、緑の角丸四角形は直線と曲線の両方で出来ています。

There are two fill styles, solid green and solid red,
and two line styles, 1-pixel black, and 2- pixel black.
The red circle and red square share the same fill and line styles.
The rounded rectangle and curved line share the same line style.

> 2つの塗りのスタイル(緑の塗り, 赤の塗り)と、
> 2つの線のスタイル(黒い1px, 黒い2px)があります。
>
> 赤い円と赤い四角形は線と塗りのスタイルを共用し、
> 緑の角丸四角形とカーブした線は線のスタイルを共用しています。

Here’s how to describe this example with the SWF file format.

> SWF上でこれらがどのように定義されているかを説明します。

### Define the fill styles:

1. First, the fill styles are defined with a FILLSTYLEARRAY. The two unique fill styles are solid red and solid green.
2. This is followed by a LINESTYLEARRAY that includes the two unique line styles: 1-pixel black, and 2-pixel black.
3. This is followed by an array of shape records (see Shape records).

> 1. 最初に 2つの塗りスタイル、単色赤と単色緑は FILLSTYLEARRAY で定義されます。
> 2. 続く LINESTYLEARRAY により 1 ピクセル黒、2 ピクセル黒の線が定義されます。
> 3. 次にシェイプレコードの配列が続きます。

All shape records share a similar structure but can have varied meaning.
A shape record can define straight or curved edge, a style change, or it can move the current drawing position.

> 全てのシェイプレコードはよく似た構造を持ちますが、それらには様々な違い(意味)があります。
> 曲がった線、まっすぐな線、スタイルの変更、描画位置の変更(move to)等が定義できます。

### Define the curved line:

1. The first shape record selects the 2-pixel-wide line style,
   and moves the drawing position to the top of the curved line by setting the StateMoveTo flag.

    > 最初のシェイプレコードで 2px 幅の線を選択し、
    > StateMoveTo フラグにより描画位置を曲がった線の一番上に移動します。

2. The next shape record is a curved edge, which ends to the bottom of the line. The path is not closed.

    > 次のシェイプレコードは曲線です。線の一番下の端へ線を引きます。パスは開いたままで閉じていません。


### Define the red square:

1. The next shape record selects the 1-pixel line style and the red fill style.
    It also moves the drawing position to the upper-left corner of the red rectangle.

    > 次のシェイプレコードで 1px 幅の線と赤い塗りを選択します。
    > また、描画位置を赤い四角形の左上に移動します。


2. The following four shape records are straight edges.
    The last edge must end at the upper- left corner.
    Flash Player requires that closed figures be joined explicitly.
    That is, the first and last points must be coincident.

    > 次の4つのシェイプレコードは直線です。
    > 最後の辺は左上隅で終了する必要があります。
    > Flash Player は明示的に閉じている図形を要求するため、
    > 最初と最後の座標が一致しなければなりません。

### Define the red circle:

1. The next shape record does not change any style settings,
    but moves the drawing position to the top of the red circle.

    > 次のシェイプレコードは線と塗りのスタイルを変更しませんが、
    > 描画位置を赤い円の一番上に移動させます。

2. The following eight shape records are curved edges that define the circle.
    Again, the path must finish where it started.

    > 続く 8 つのシェイプレコードで曲がった線を定義し、円を描きます。
    > また、赤い四角形と同じように最初と最後の座標を同じ位置にします。

### Define the green rounded-rectangle:

1. The next shape record selects the 2-pixel-wide line style, and the green fill.
    It also moves the drawing position to the upper left of the rounded-rectangle.

    > 次のシェイプレコードで 2px 幅の線と緑の塗りを選択し、
    > 描画位置を角丸四角形の左上に移動します。

2. The following twelve shape records are a mixture of straight shape records (the sides) interspersed with curved shape records (the rounded corners).
    The path finishes where it began.

    > 続く12個のシェイプレコードで直線と曲線を組み合わせ、角丸四角形を定義します。
    > パスの終点は始点と同じになります。

## Shape structures

### FillStyles

The SWF file format supports three basic types of fills for a shape.

> SWFは、シェイプの塗りについて、3つの基本的なスタイルをサポートしています。

- Solid fill A simple RGB or RGBA color that fills a portion of a shape.
    An alpha value of 255 means a completely opaque fill.
    An alpha value of zero means a completely transparent fill.
    Any alpha between 0 and 255 will be partially transparent.

    > 単色塗り
    >
    > RGB または RGBA の色でシェイプを塗りつぶします。
    > アルファ値の 255 は完全に不透明な状態、 0 は完全に透明な状態を表します。
    > 間の色は透明と不透明の中間です。

- Gradient Fill A gradient fill can be either a linear or a radial gradient.
    For an in-depth description of how gradients are defined, see Gradients.

    > グラデーション塗り
    >
    > 線形または円形のグラデーションで塗ります。
    > 詳しくは グラデーション のところを見てください。

- Bitmap fill Bitmap fills refer to a bitmap characterId.
    There are two styles: clipped and tiled.
    A clipped bitmap fill repeats the color on the edge of a bitmap if the fill extends beyond the edge of the bitmap.
    A tiled fill repeats the bitmap if the fill extends beyond the edge of the bitmap.

    > ビットマップ塗り
    >
    > ビットマップ塗りはビットマップのキャラクタ ID を参照します。
    > クリップとタイルの 2 つのスタイルから塗り方を選べます。
    > クリップビットマップ塗りモードは、ビットマップの端より大きい範囲が塗られた場合、端の色をずっと繰り返します。
    > タイル塗りはビットマップの端より大きい範囲が塗られた場合、ビットマップを繰り返します。

### FILLSTYLEARRAY

A fill style array enumerates a number of fill styles. The format of a fill style array is described in the following table:

> FILLSTYLEARRAY は塗りのスタイルの配列です。

| field                     | type          | SWF |             |
|---------------------------|---------------|-----|-------------|
| FillStyleCount            | UI8           | 1+  | FillStyles の数 |
| FillStyleCountExtended    | If FillStyleCount = 0xFF, UI16 | 1+ | FillStyles の拡張カウント<br />(Shape2 と Shape3 のみサポート) |
| FillStyles                | FILLSTYLE[FillStyleCount] | 1+ | 塗りスタイルの配列 |

### FILLSTYLE

The format of a fill style value within the file is described in the following table:

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| FillStyleType             | UI8               | 1+  | 塗りスタイルのタイプ |
| Color                     | RGBA or RGB       | 1+  | 不透明度情報付きの単色塗りの色 |
| GradientMatrix            | MATRIX or none    | 1+  | グラデーション塗り用の Matrix |
| Gradient                  | GRADIENT or FOCALGRADIENT or none | 1+, 8+ | グラデーション塗り |
| BitmapId                  | UI16 or none      | 1+  | ビットマップ塗り用の Bitmap のCharacterID |
| BitmapMatrix              | MATRIX or none    | 1+  | ビットマップ塗り用の Matrix |

- Type of fill style:

    > FillStyleType は以下の値を取ります
    >
    > - 0x00 = 単色塗り
    > - 0x10 = 線形グラデーション塗り
    > - 0x12 = 円形グラデーション塗り
    > - 0x13 = 焦点付き円形グラデーション塗り (SWF 8 以降のみ)
    > - 0x40 = 繰り返しビットマップ塗り
    > - 0x41 = クリッピングビットマップ塗り
    > - 0x42 = スムーズでない繰り返しビットマップ塗り
    > - 0x43 = スムーズでないクリッピングビットマップ塗り
- Color
    - FillStyleType === 0x00 で RGBA になります
    - それ以外なら RGB になります
- GradientMatrix
    - FillStyleType が 0x10, 0x12, 0x13 の何れかなら MATRIX になります
- Gradient
    - FillStyleType が 0x10 または 0x12 なら GRADIENT になります
    - FillStyleType が 0x13 なら FOCALGRADIENT になります(SWF8+)
- BitmapId
    - FillStyleType が 0x40, 0x41, 0x42, 0x43 の何れかなら UI16 になります
- BitmapMatrix
    - FillStyleType が 0x40, 0x41, 0x42, 0x43 の何れかなら MATRIX になります

### Line styles

A line style array enumerates a number of line styles.

### LINESTYLEARRAY

The format of a line style array is described in the following table:

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| LineStyleCount            | UI8               | 1+  | 線スタイルの数 |
| LineStyleCountExtended    | UI16 or none      | 1+  | 線スタイルの拡張カウント |
| LineStyles                | LINESTYLE[count] or LINESTYLE2[count] or none | 1+ | 線スタイルの配列 |

- LineStyleCountExtended
    - LineStyleCount = 0xFF なら UI16 になります
- LineStyles
    - Shape1, Shape2, Shape3 の何れかなら、LINESTYLE[count] になります
    - Shape4 なら LINESTYLE2[count] になります

### LINESTYLE

A line style represents a width and color of a line. The format of a line style value within the file is described in the following table:

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Width                     | UI16              | 1+  | twips 単位の線の太さ |
| Color                     | RGB or RGBA       | 1+  | 色の値 |

- Color
    - Shape1 または Shape2 なら RGB
    - Shape3 なら RGBA

Note 1: Before the introduction of LINESTYLE2 in SWF 8, all lines in the SWF file format have rounded joins and round caps. Different join styles and end styles can be simulated with a very narrow shape that looks identical to the desired stroke.

> Note 1: SWF 8 で LINESTYLE2 が追加される前まで、全ての線は丸いキャップと
> 丸い連結を使っていました。他のキャップと連結を使うときは
> 極細の線を使っていました。

Note 2: The SWF file format has no native support for dashed or dotted line styles. A dashed line can be simulated by breaking up the path into a series of short lines.

> Note2: SWF ファイルフォーマットでは点線をサポートしていません。
> 点線を使うときは短い線をいくつも使って擬似点線を作ってください。


### LINESTYLE2

LINESTYLE2 builds upon the capabilities of the LINESTYLE record by allowing the use of new types of joins and caps as well as scaling options and the ability to fill a stroke. In order to use LINESTYLE2, the shape must be defined with DefineShape4—not DefineShape, DefineShape2, or DefineShape3.

> LINESTYLE2 は LINESTYLE レコードが拡張されたもので、新しい連結とキャップ、スケーリングオプションと線の塗りが追加されました。
> LINESTYLE2 を使うときは DefineShape, DefineShape2, DefineShape3 タグではダメで、DefineShape4 を使う必要があります。

While the LINESTYLE record permits only rounded joins and round caps, LINESTYLE2 also supports miter and bevel joins, and square caps and no caps. The following diagram illustrates the complete array of joins and caps:

> LINESTYLE は丸い連結と丸いキャップのみサポートされていましたが、LINESTYLE2 では マイター連結、べベル連結、矩形キャップ、キャップなしが選択できます。
> 次の図は、全てのキャップと連結を表しています。

![](http://gyazo.com/85a81d7635295dc461cf9eff800c9b66.png)


When using LINESTYLE2 for a miter join, a MiterLimitFactor must be specified and is used to calculate the maximum miter length:

> LINESTYLE2 でマイター連結を使うとき、MiterLimitFactor を必ず指定し、最大マイター長を計算する必要があります。

Maximum miter length = LINESTYLE2 MiterLimitFactor * LINESTYLE2 Width

> 最大マイター長 = LINESTYLE2.MiterLimitFactor * LINESTYLE2.Width

If the miter join exceeds the maximum miter length, Flash Player will cut off the miter. Note that MiterLimitFactor is an 8.8 fixed-point value.

> マイター連結が最大マイター長を超えた場合、Flash Player は マイターを切断します。
> MiterLimitFactor は 8.8 の固定小数点形式です。

LINESTYLE2 also includes the option for pixel hinting to correct blurry vertical or horizontal lines.

> LINESTYLE2 にはピクセルヒンティングオプションもあり、垂直または水平線にきちんとにじみをかけます。


| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Width                     | UI16              | ?   | twips 単位の線の太さ |
| StartCapStyle             | UB[2]             | ?   | 最初のキャップスタイル |
| JoinStyle                 | UB[2]             | ?   | 連結スタイル |
| HasFillFlag               | UB[1]             | ?   | 塗り |
| NoHScaleFlag              | UB[1]             | ?   | 1 なら 水平方向にオブジェクトが伸ばされた時に線の太さを変えない |
| NoVScaleFlag              | UB[1]             | ?   | 1 なら 垂直方向にオブジェクトが伸ばされた時に線の太さを変えない |
| PixelHintingFlag          | UB[1]             | ?   | 1 なら 全てのアンカーの位置がピクセル単位に整列される |
| Reserved                  | UB[5]             | ?   | 常に 0 |
| NoClose                   | UB[1]             | ?   | 1 なら 線の最後の位置が最初の位置と合っていない時、パスを閉じない。<br /> FlashPlayer は連結の変わりに端にキャップを適用する |
| EndCapStyle               | UB[2]             | ?   | 最後のキャップスタイル |
| MiterLimitFactor          | If JoinStyle = 2, UI16 | ? | 8.8 固定小数点形式 |
| Color                     | If HasFillFlag = 0, RGBA | ? | アルファ付きの色の値 |
| FillType                  | If HasFillFlag = 1, FILLSTYLE | ? | このパスに適用する塗り |

- StartCapStyle と EndCapStyle は以下の何れかになります
    - 0 = 丸いキャップ
    - 1 = キャップなし
    - 2 = 四角いキャップ

- JoinStyle は以下の何れかになります
    - 0 = ラウンドジョイン
    - 1 = べベルジョイン
    - 2 = マイタージョイン

- HasFillFlag は以下の何れかになります
    - 0 Color で指定された塗り
    - 1 FillType で指定された塗り

## Shape structures

The SHAPE structure defines a shape without fill style or line style information.

### SHAPE

SHAPE is used by the DefineFont tag, to define character glyphs.

> SHAPE は DefineFont タグでキャラクタグリフを定義するために使われます。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| NumFillBits               | UB[4]             | 1+  | 塗りインデックスの数 |
| NumLineBits               | UB[4]             | 1+  | 線インデックスの数 |
| ShapeRecords              | SHAPERECORD[1以上] | 1+  | シェイプレコード |

### SHAPEWITHSTYLE

The SHAPEWITHSTYLE structure extends the SHAPE structure by including fill style and line style information.
SHAPEWITHSTYLE is used by the DefineShape tag.

> SHAPEWITHSTYLE 構造体は SHAPE を拡張したもので、塗りスタイルと線スタイルを含みます。
> SHAPEWITHSTYLE は DefineShape タグで使われます。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| FillStyles                | FILLSTYLEARRAY    | ?   | 塗りスタイルの配列 |
| LineStyles                | LINESTYLEARRAY    | ?   | 線スタイルの配列 |
| NumFillBits               | UB[4]             | ?   | 塗りインデックスの数 |
| NumLineBits               | UB[4]             | ?   | 線インデックスの数 |
| ShapeRecords              | SHAPERECORD[1以上] | ?  | シェイプレコード |

Note: The LINESTYLELARRAY and FILLSTYLEARRAY begin at index 1, not index 0.

> Note: LINESTYLELARRAY と FILLSTYLEARRAY はインデックス値 0 からではなく、1 から始まります。

The following diagram illustrates the SHAPEWITHSTYLE structure.

> 次の図は、 SHAPEWITHSTYLE 構造体を表しています。

![](http://gyazo.com/b8ca501b5c5703a652a6c58ad4c5eb77.png)

First, the Fill styles and Line styles are defined.
These are defined only once and are referred to by array index.

The blue area represents the array of Shape records.
The first shape record selects a fill from the fill style array, and moves the drawing position to the start of the shape.
This is followed by a series of edge records that define the shape.
The next record changes the fill style, and the subsequent edge records are filled using this new style.

This tag is a completely autonomous object.
The style change records only refer to fill and line styles that have been defined in this tag.

> 最初に、塗りスタイルと線スタイルが定義されています。
> これらは一度だけ定義され、あとは配列のインデックス値で参照されます。
>
> 図の青い部分はシェイプレコードの配列を表しています。
> 最初のシェイプレコードは塗りスタイル配列から塗りを選択し、描画位置をシェイプの開始地点に移動しています。
> これに一連の辺のレコードが続いています。
> 次のレコードでは塗りスタイルを変更していて、続く辺のレコードではこのスタイルが使われます。
>
> このタグは完全に自律的なオブジェクトで、スタイル変更レコードは塗りと線のスタイルをこのタグ内から参照しています。

## Shape record

There are four types of shape records:

> シェイプレコードには次の4つの種類があります。

- End shape record
- Style change record
- Straight edge record
- Curved edge record

Each shape record begins with a TypeFlag. If the TypeFlag is zero, the shape record is a non- edge record, and a further five bits of flag information follow.

> shape record は TypeFlag から始まります。
> もし TypeFlag が 0 なら、その shape record は終端ではなく、さらに 5bit のフラグ情報が続きます。

### EndShapeRecord

The end shape record simply indicates the end of the shape record array. It is a non-edge record with all five flags equal to zero.

> End shape record はレコードの配列の終端を示します。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| TypeFlag                  | UB[1]             | ?   | 辺のレコードではないので常に 0 |
| EndOfShape                | UB[5]             | ?   | シェイプの終端フラグ。常に 0 |


### StyleChangerEcord

The style change record is also a non-edge record. It can be used to do the following:
> スタイルの変更レコードは、辺レコードではありません。
> このレコードは次の操作を実行するために使用されます。

1. Select a fill or line style for drawing.
    > 塗りと線のスタイルを選択します

2. Move the current drawing position (without drawing).
    > 現在位置を変更します(描画はしません)

3. Replace the current fill and line style arrays with a new set of styles.
    > 現在の塗りと線のスタイルの配列を新しいスタイルセットに差し替えます


Because fill and line styles often change at the start of a new path,
it is useful to perform more than one action in a single record.
For example, say a DefineShape tag defines a red circle and a blue square.
After the circle is closed, it is necessary to move the drawing position,
and replace the red fill with the blue fill.
The style change record can achieve this with a single shape record.

> 塗りつぶしと線のスタイルは、多くの場合、新しいパスの開始時に変化するので、
> それは単一のレコードに複数のアクションを実行されるために利用できます。
>
> 例えば、DefineShape で赤円と青四角を定義し、円を閉じた後に描画位置を移動し、塗りの色を青から赤に交換します。
> スタイルの変更レコードは、単一の形状レコードでこれらを達成することができます。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| TypeFlag                  | UB[1]             | ?   | 辺のレコードではないので常に 0 |
| StateNewStyles            | UB[1]             | ?   | 新しいスタイルフラグ DefineShape2 と DefineShape3 でしか使わない |
| StateLineStyle            | UB[1]             | ?   | 線スタイル変更フラグ |
| StateFillStyle1           | UB[1]             | ?   | 塗りスタイル 1 変更フラグ |
| StateFillStyle0           | UB[1]             | ?   | 塗りスタイル 0 変更フラグ |
| StateMoveTo               | UB[1]             | ?   | 移動フラグ |
| MoveBits                  | If StateMoveTo, UB[5]             | ? | 移動用フィールドで使うビット数 |
| MoveDeltaX                | If StateMoveTo, SB[MoveBits]      | ? | X の移動量 |
| MoveDeltaY                | If StateMoveTo, SB[MoveBits]      | ? | Y の移動量 |
| FillStyle0                | If StateFillStyle0, UB[FillBits]  | ? | 塗りスタイル 0 |
| FillStyle1                | If StateFillStyle1, UB[FillBits]  | ? | 塗りスタイル 1 |
| LineStyle                 | If StateLineStyle, UB[LineBits]   | ? | 線スタイル |
| FillStyles                | If StateNewStyles, FILLSTYLEARRAY | ? | 新しい塗りスタイルの配列 |
| LineStyles                | If StateNewStyles, LINESTYLEARRAY | ? | 新しい線スタイルの配列 |
| NumFillBits               | If StateNewStyles, UB[4]          | ? | 新しいスタイルの塗りインデックス |
| NumLineBits               | If StateNewStyles, UB[4]          | ? | 新しいスタイルの線インデックス |

MoveDeltaX and MoveDeltaY are relative to the shape origin.

> MoveDeltaX と MoveDeltaY は shape の中心からの相対座標です。

The style arrays begin at index 1, not index 0.
FillStyle = 1 refers to the first style in the fill style array,
FillStyle = 2 refers to the second style in the fill style array, and so on.
A fill style index of zero means the path is not filled, and a line style index of zero means the path has no stroke.
Initially the fill and line style indices are set to zero-no fill or stroke.

> スタイルの配列のインデックスは1から始まります(ゼロではありません)。
> FillStyle = 1 は fill style array の最初のスタイルを参照します。
> FillStyle = 2 は fill style array の2番目のスタイルを参照します。以降も同様です。
> fill style index がゼロの場合は、パスが塗られていない事を意味します。
> そして、line style index がゼロの場合は、path がストロークを持っていない事を意味します。
> fill style の初期値は「塗り無し」で、line style の初期値は「ストロークなし」です。

#### FillStyle0 and FillStyle1

![](http://gyazo.com/f5c8b956fa924bf72cf5ae679a98a60a.png)

The Adobe Flash authoring tool supports two fill styles per edge,
one for each side of the edge: FillStyle0 and FillStyle1.
For shapes that don’t self-intersect or overlap,
FillStyle0 should be used. For overlapping shapes the situation is more complex.

> Flash オーサリングツールは、1つの辺の両側にそれぞれ異なるスタイルを適用できます。これを FillStyle0 と FillStyle1 と呼びます。
> シェイプが自身とオーバーラップしない場合は FillStyle0 が使われます。オーバーラップする場合は、より複雑になります。

For example, if a shape consists of two overlapping squares,
and only FillStyle0 is defined, Flash Player renders a ‘hole’ where the paths overlap.
This area can be filled using FillStyle1.

In this situation, the rule is that for any directed vector,
FillStyle0 is the color to the left of the vector,
and FillStyle1 is the color to the right of the vector (as shown in the following diagram).

> 例: シェイプは2つのオーバーラップする正方形を含んでいます。そして FillStyle0 のみが定義されている場合に、
> Flash Player はパスが重なる部分を「穴」としてレンダリングします。
> この穴のエリアは FillStyle1 を使うと埋めることができます。
>
> このような場合は、矢印の左側と右側で利用するスタイルが異なります。
> 左側の色は FillStyle0 になり、右側の色は FillStyle1 になります(次の図を見てください)。

![](http://gyazo.com/7dc4213c172b168f9403bda4a4a759b8.png)

Note: FillStyle0 and FillStyle1 should not be confused with FILLSTYLEARRAY indices.
FillStyle0 and FillStyle1 are variables that contain indices into the FILLSTYLEARRAY.

> Note: FillStyle0 と FillStyle1 は塗りつぶしスタイル配列のインデックスと混同しないでください。
> FillStyle0 と FillStyle1 は塗りつぶしスタイルの配列へのインデックスが含まれている変数です。
>

![](http://gyazo.com/372f31cf3564067512a3e1549a08b38b.png)

> オレンジ色の ! の先にある、f0=3 と f1=0 は FillStyle0=Blue と FillStyle1=undefined という意味になります。
>
> 塗りの方向は下向きの矢印(↓)なので、矢印の左側(矩形の内側)が FillStyle0(つまりBlue)で塗りつぶされます。
> ↓の右側(矩形の外側)は、FillStyle1(つまりundefined)で塗りつぶされます(つまり塗りつぶされません)。


### Edge records

Edge records have a TypeFlag of 1. There are two types of edge records: straight and curved. The StraightFlag determines the type.

> Edge record はストレートとカーブの2種類を扱います。どちらの種類なのかは StraightFlag で決定します。


### StraightEdgeRecord

The StraightEdgeRecord stores the edge as an X-Y delta.
The delta is added to the current drawing position, and this becomes the new drawing position.
The edge is rendered between the old and new drawing positions.

> StraightEdgeRecord は、X-Y の delta 情報を扱います。
> delta を現在の描画位置(x,y)に加算します。これは次の描画位置になります。
> 辺は、古い描画位置と新しい描画位置の間に描画されます。

Straight edge records support three types of lines:
> Straight edge records は以下の3種類の線をサポートします

1. General lines.
    > 直線

2. Horizontal lines.
    > 水平線

3. Vertical lines.
    > 垂直線

General lines store both X and Y deltas,
the horizontal and vertical lines store only the X delta and Y delta respectively.

> 直線は X と Y の両方の delta を持ちます。
> 水平線と垂直線はそれぞれ X または Y の delta 情報のみを持ちます。


| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| TypeFlag                  | UB[1]             | ?   | 辺のレコードなので常に 1 |
| StraightFlag              | UB[1]             | ?   | 直線の辺なので常に 1 |
| NumBits                   | UB[4]             | ?   | 値ごとのビット数 (実際に使われる値より 2 小さい) |
| GeneralLineFlag           | UB[1]             | ?   | 1: 一般的な線, 0: 垂直/水平線 |
| VertLineFlag              | If GeneralLineFlag = 0, SB[1] | 1: 垂直線, 0: 水平線 |
| DeltaX                    | If GeneralLineFlag = 1 or if VertLineFlag = 0 | SB[NumBits+2] | X 移動量 |
| DeltaY                    | If GeneralLineFlag = 1 or if VertLineFlag = 1 | SB[NumBits+2] | Y 移動量 |

### CurvedEdgeRecord

The SWF file format differs from most vector file formats by using Quadratic Bezier curves rather than Cubic Bezier curves.
PostScript uses Cubic Bezier curves, as do most drawing applications.
The SWF file format uses Quadratic Bezier curves because they can be stored more compactly, and can be rendered more efficiently.
The following diagram shows a Quadratic Bezier curve and a Cubic Bezier curve.

> 一般的なベクターフォーマットは 2次ベジェ曲線 よりも 3次ベジェ曲線を多用しています。
> PostScript は 3次ベジェ曲線 を使用しています、多くのアプリケーションもそうです。
> SWFは2次ベジェ曲線を使っています。なぜならより効率的にすることが可能だからです。
>
> 訳: 円を2次ベジェ曲線 x 4つの集合で表現しようとするため歪な円になってしまう。
>
> 次の図は、2次ベジェ曲線(左)と 3次ベジェ曲線(右) を示しています。

![](http://gyazo.com/38a8e1c59782844333fe320015695bc3.png)

A Quadratic Bezier curve has 3 points: 2 on-curve anchor points, and 1 off-curve control point.
A Cubic Bezier curve has 4 points: 2 on-curve anchor points, and 2 off-curve control points.
The curved-edge record stores the edge as two X-Y deltas.
The three points that define the Quadratic Bezier are calculated like this:

> 2次ベジェ曲線は3つの点を持ちます。2つのアンカーポイントと、1つの制御点です。
>
> 3次ベジェ曲線は4つの点を持ちます。2つのアンカーポイントと、2つの制御点です。
> 2次ベジェ曲線レコードの辺は、2組みの x,y delta を持ちます。
> 2次ベジェ曲線を定義する3点は次のように計算されます:

1. The first anchor point is the current drawing position.
    > 最初のアンカーポイントは、現在の描画位置です。

2. The control point is the current drawing position + ControlDelta.
    > 次の制御点は、現在の描画位置 + ControlDelta です。

3. The last anchor point is the current drawing position + ControlDelta + AnchorDelta. The last anchor point becomes the current drawing position.
    > 最後のアンカーポイントは、現在の描画開始位置 + コントロールデルタ + アンカーデルタです。最後のアンカーポイントが次の描画開始位置になります。


| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| TypeFlag                  | UB[1]             | 1+  | 辺のレコードなので常に 1 |
| StraightFlag              | UB[1]             | 1+  | カーブエッジなので常に 0 |
| NumBits                   | UB[4]             | 1+  | 値ごとのビット数 (実際に使われる値より 2 小さい) |
| ControlDeltaX             | SB[NumBits+2]     | 1+  | X コントロールポイントの変化 |
| ControlDeltaY             | SB[NumBits+2]     | 1+  | Y コントロールポイントの変化 |
| AnchorDeltaX              | SB[NumBits+2]     | 1+  | X アンカーポイントの変化 |
| AnchorDeltaY              | SB[NumBits+2]     | 1+  | Y アンカーポイントの変化 |

### Converting between quadratic and cubic Bezier curves

Replace the single off-curve control point of the quadratic Bezier curve with two new off-curve control points for the cubic Bezier curve.
Place each new off-curve control point along the line between one of the on-curve anchor points and the original off-curve control point.
The new off-curve control points should be 2/3 of the way from the on-curve anchor point to the original off-curve control point.
The diagram of quadratic and cubic Bezier curves above illustrates this substitution.

> 2次ベジェ曲線の1つの制御点は、2つの3次ベジェ曲線の制御点と交換できます。
> (略...)
> 新しい制御点は、元の制御点にアンカーポイントから2/3の位置にする必要があります。
> 2次と3次ベジェ曲線の図は、この置換について示しています。

A cubic Bezier curve can be approximated only with a quadratic Bezier curve,
because you are going from a third-order curve to a second-order curve.
This involves recursive subdivision of the curve,
until the cubic curve and the quadratic equivalent are matched within some arbitrary tolerance.

> 3次曲線は2次曲線から構成されているため、3次ベジェ曲線は、2次ベジエ曲線で近似することができます。
> 曲線の再帰的な細分化を伴いますが、許容範囲内の結果を得ることができます。
> (TODO: 訳をあとで見直す)

For a discussion of how to approximate cubic Bezier curves with quadratic Bezier curves see the following:

> 2次ベジェ曲線で3次ベジェ曲線を近似する方法の議論については以下を参照してください：

- Converting Bezier Curves to Quadratic Splines at http://steve.hollasch.net/cgindex/curves/cbez-quadspline.html
- TrueType Reference Manual, Converting Outlines to the TrueType Format at https://developer.apple.com/fonts/TrueType-Reference-Manual/

[CharacterId]: ./SWFFileStructure#characterid
