# BasicDataTypes

## Index

- [Coordinates and Twips (座標系とtwips)](#coordinates-and-twips)
- [Integer types and byte order (整数型とバイトオーダー)](#integer-types-and-byte-order)
- [Fixed-point numbers (固定小数点数)](#fixed-point-numbers)
- [Floating-point numbers (浮動小数点数)](#floating-point-numbers)
- [Encoded integers (エンコードされた整数)](#encoded-integers)
- [Bit values (ビット値)](#bit-values)
- [String values (文字列の値)](#string-values)
- [Langcode code (言語コード)](#langcode-code)
- [RGB color record (色レコード)](#rgb-color-record)
- [RGBA color with alpha record (透明度付き色レコード)](#rgba-color-with-alpha-record)
- [ARGB color with alpha record (透明度付き色レコード)](#argb-color-with alpha-record)
- [Rectangle record (矩形レコード)](#rectangle-record)
- [Matrix record (MATRIX レコード)](#matrix-record)
- [Color transform record (色変換レコード)](#color-transform-record)
- [Color transform with alpha (透明度付き色変換レコード)](#color-transform-with-alpha)

## Coordinates and Twips

- Flash Player は x,y座標を整数値として扱います。左上が x = 0, y = 0 です
- x, y 座標の少数部分の値を表現するために twips という独自の単位があります。1px は 20 twips です
    - 19 twips のように 1px 未満の端数は、アンチエイリアス(滲んだ状態)で表現します

```
+------------+ x = 20px = 400twips
|            |
|            |
|            |
|            |
+------------+
y = 20px = 400twips
```

## Integer types and byte order

SWF には符号あり/なしの 8, 16, 32, 64bit 整数型が存在します

| type    | sign     | bits   | SWF |
|---------|----------|--------|-----|
| <a name="si8"> SI8 </a> | signed   |  8     | 1+  |
| <a name="si16">SI16</a> | signed   | 16     | 1+  |
| <a name="si32">SI32</a> | signed   | 32     | 1+  |
| <a name="ui8"> UI8 </a> | unsigned |  8     | 1+  |
| <a name="ui16">UI16</a> | unsigned | 16     | 1+  |
| <a name="ui32">UI32</a> | unsigned | 32     | 1+  |
| SI8[n]  | signed   |  8 x n | 1+  |
| SI16[n] | signed   | 16 x n | 1+  |
| UI8[n]  | unsigned |  8 x n | 1+  |
| UI16[n] | unsigned | 16 x n | 1+  |
| UI24[n] | unsigned | 24 x n | 1+  |
| UI32[n] | unsigned | 32 x n | 1+  |
| UI64[n] | unsigned | 64 x n | 1+  |

- 整数はリトルエンディアンで保存と読み出しを行います(x86と同様)
    - 0x456e7120 (32bit) は SWF file では `20716e45` として保存されています
    - 0xe712 (16bit) は同様に `12e7` となります
- 整数型はバイト境界に沿ってパディングされている必要があります

```
// 擬似コード
var swf = new SWFLoader("a.swf");

// 先頭から 300 byte の位置にあるUI32型の数値 "20716e45" (0x456e7120) を読み出す
swf.setCursor(300).read32(); // 0x456e7120 (32bit)

// 先頭から 310 byte の位置にあるUI16型の数値 "12e7" (0x0000e712) を読みだす
swf.setCursor(310).read16(); // 0x0000e712 (16bit)
```

## Fixed-point numbers

SWF は固定小数点と浮動小数点を扱う事ができますが、
バイナリサイズを優先するために IEEE754 ではなく、独特の形式で保存しています

| type    | format       | bits  | SWF |
|---------|--------------|-------|-----|
| <a name="fixed">FIXED</a>   | 16.16        | 32    | 1+  |
| <a name="fixed8">FIXED8</a> | 8.8          | 16    | 8+  |

- FIXED(32bit 固定小数点数)は 32 bit 整数と同じように、リトルエンディアンでバイト境界に沿ってパディングされています
    - 32bit 固定小数点は 16.16 形式で、16 bit の整数部と 16 bit 小数部に分かれています
- FIXED8 型(16bit 固定小数点数)は 16 bit 整数と同じように、リトルエンディアンでバイト境界に沿ってパディングされています
    - 16bit 固定小数点は 8.8 形式で 8 bit の整数部と 86 bit 小数部に分かれています

```
// 擬似コード
var swf = new SWFLoader("a.swf");

// 先頭から 320 byte の位置にある FIXED型の数値 "00800700" (0x0007.0x8000) を読み出す
swf.setCursor(320).readFixed(); // 0x0007.0x8000
```

## Floating-point numbers

浮動小数点数は IEEE 754 と同じ内部表現を使用しています

| type    | format       | bits  | SWF |
|---------|--------------|-------|-----|
| <a name="float">FLOAT</a>     | IEEE754      | 32    | 8+  |
| <a name="float16">FLOAT16</a> | IEEE754 like | 16    | 8+  |
| <a name="double">DOUBLE</a>   | IEEE754      | 64    | 8+  |

- FLOAT16 は FLOAT と似ていますが、指数部と仮数部の長さ(精度)が異なります
    - 符号が 1 bit, 指数部が 5 bit, 仮数部が 10 bit でできています

## Encoded integers

| type       | format  | bits      | SWF |
|------------|---------|-----------|-----|
| <a name="encodedu32">EncodedU32</a> | 特殊    | 32 x 1〜5 | 9+  |

- EncodedU32(32-bit 符号無しのエンコードされた整数)はサイズが1〜5byteで可変です
    - 大きな値ほど大きな保存領域が必要になります
    - 先頭ビットを見て後続データ有り無しを判断します(UTF-8の考え方に類似しています)

```c
// エンコードアルゴリズムの擬似コード
// まず1byteをreadする
// 最上位ビットが0なら後続するデータなし(そこで読み込みを終了する)
// 最上位ビットが1なら後続データがあるため次の1byteを読み込む
// 最上位ビットを無視した残り 7bit に有効な値が格納されている

Uint32 GetEncodedU32(unsigned char*& pos) {
    Uint32 result = pos[0]; // read 1 byte

    if (!(result & 0x80))   {
        pos++;
        return result;
    }
    result = (result & 0x7f) | pos[1] << 7;
    if (!(result & 0x4000)) {
        pos += 2;
        return result;
    }
    result = (result & 0x3fff) | pos[2] << 14;
    if (!(result & 0x200000)) {
        pos += 3;
        return result;
    }
    result = (result & 0x1fffff) | pos[3] << 21;
    if (!(result & 0x10000000)) {
        pos += 4;
        return result;
    }
    result = (result & 0x0fffffff) | pos[4] << 28;
    pos += 5;
    return result;
}
```

## Bit values

ビット型は可変長のビットフィールドです

| 型        | format       | bits  | SWF |
|-----------|--------------|-------|-----|
| <a name="sb">SB</a>[nBits] | 符号無し整数 | nBits | 1+  |
| <a name="ub">UB</a>[nBits] | 符号付き整数 | nBits | 1+  |
| <a name="fb">FB</a>[nBits] | 符号付き固定小数点数 | 最大32bit | 1+  |

- パディング
    - UI8 や UI16 などの整数型は常にバイト境界にパディングする必要がありますが  
      ビット型はバイト境界に沿う必要はありません
    - ビット型 + 整数型のようにパディングが必要な場合は、ビット型の最後のバイトの残りを 0 で埋めます
- エンディアン
    - ビット型はビッグエンディアンです。左端が first bit になります
        - 符号付き整数は 2の補数で表現します
            - 最上位ビットが 1 なら負です
            - 最上位ビットが 0 なら正です
            - 2の補数は、正の値を反転し +1 した値になります
- FB[nBits] は、32 bit の 16.16 符号付きの固定小数点数で、上位 16 bit は整数、下位 16 bit は小数を表します
    - 固定小数点ビット型は符号付きビット型の値と見た目は同じであっても、解釈の仕方が異なります

```
// 0x01 の2の補数は 0xFF
0x01 (0b0000,0b0001)(元の値)
0xFE (0b1111,0b1110)(反転)
0xFF (0b1111,0b1111)(+1)
```

```
19 bit 符号付きビット型の   0x30000 は 196608 になるが
19 bit 固定小数点ビット型の 0x30000 (0b11,0b00000000,0b00000000) は 3.0 になる

19 bit のうち上位が3bits, 下位が16bits で 3.16 の構成になる
```

```
Bit value を 9つ +  U16 value を 1つ含む 64bit の bit stream は以下のように分解できる
UI16 の前に zero padding が挿入されている

--------        --------        --------        --------
0101101010010010010111100100011010111001100100000100110010101101
                                            ----
                                              A
------                                        |                  Bit value 1
      -----                                   |                  Bit value 2
           ------                             |                  Bit value 3
                 ----                         |                  Bit value 4
                     --------                 |                  Bit value 5
                             ---              |                  Bit value 6
                                -----         |                  Bit value 7
                                     ---      |                  Bit value 8
                                        ----  |                  Bit value 9
                                            ----                 zero padding
                                                ---------------- UI16
```


### Using bit values

[RECT](#rect) 構造体を例に Bit value の扱いを解説します

| field         | type          |                 |
|---------------|---------------|-----------------|
| Nbits         | UB[5]         | 矩形のそれぞれのフィールドで使われるビット数 |
| Xmin          | SB[Nbits]     | 矩形の最小 X 座標 |
| Xmax          | SB[Nbits]     | 矩形の最大 X 座標 |
| Ymin          | SB[Nbits]     | 矩形の最小 Y 座標 |
| Ymax          | SB[Nbits]     | 矩形の最大 Y 座標 |

Nbits の値は Xmin, Xmax, Ymin, Ymax のうち、一番多くのビットを必要とするフィールドにより決定されます

例えば、次のようなデータが RECT 構造体に入っていた場合は、
結果として Ymax が 1bit(符号) + 10bit(データ) の合計 11bit を要求します

| field | value | value(binary) | binary length |
|-------|-------|---------------|---------------|
| Xmin  | 127   | 1111111       | 7 bits        |
| Xmax  | 260   | 100000100     | 9 bits        |
| Ymin  | 15    | 1111          | 4 bits        |
| Ymax  | 514   | 1000000010    | 10 bits       |

Ymax が 11bit を要求するため、
それに引きづられる形で Xmin, Xmax, Ymin, Ymax が全て 11bit を要求します

結果、上記のRECT値は以下の形式で保存され、合計で 5 + 11 * 4 = 49 bit を必要とします

| field | value                 |                      |
|-------|-----------------------|----------------------|
| Nbits | UB[5]  = 01011        | 必要なビット数 (11)  |
| Xmin  | SB[11] = 00001111111  | twip 単位の最小 X 座標 (127) |
| Xmax  | SB[11] = 00100000100  | twip 単位の最大 X 座標 (260) |
| Ymin  | SB[11] = 00000001111  | twip 単位の最小 Y 座標 (15)  |
| Ymax  | SB[11] = 01000000010  | twip 単位の最大 Y 座標 (514) |

## String values

<a name="string">String</a> 型は NULL で終端する文字列です

| type          | format       | bits            | SWF | encoding   |
|---------------|--------------|-----------------|-----|------------|
| UI8[n]        | chars + null | n * 8 + 8(null) | 1+  | ANSI       |
| UI8[n]        | chars + null | n * 8 + 8(null) | 1+  | SHIFT-JIS  |
| UI8[n]        | chars + null | n * 8 + 8(null) | 6+  | UTF-8      |

- SWFのStringは ANSI(ASCII) または SHIFT-JIS でエンコードされています(SWF1 から SWF5 まで)
    - [UNSPEC][] このエンコーディング方式を示すフラグが欠如した実装方法は混乱の元となったためSWF6で廃止されました
- SWF 6 からは常に UTF-8 でエンコードされています(SWF6+)

## Langcode code

Flash Player は <a name="languagecode">LanguageCode</a> を参考にテキストの禁則文字(改行の仕様)と、デバイスフォントの代替フォントの決定を行います

| type          | format         | bits      | SWF |
|---------------|----------------|-----------|-----|
| UI8           | LanguageCode   | 8         | 1+  |

- LanguageCode = 0 はコンテンツ側が特に言語を指定しないことを表す特別な値です
    - Flash Player 側の判断でコンテンツに使用する言語が決定されます

| LanguageCode  |                     |
|---------------|---------------------|
| 0             | Default             |
| 1             | Latin               |
| 2             | Japanese            |
| 3             | Korean              |
| 4             | Simplified Chinese  |
| 5             | Traditional Chinese |

## RGB color record

<a name="rgb">RGB</a> 型は 赤,緑,青を 8 x 3 = 24 bit で表現します

| field         | type        | bits | SWF |          |
|---------------|-------------|------|-----|----------|
| Red           | UI8         | 8    | 1+  |          |
| Green         | UI8         | 8    | 1+  |          |
| Blue          | UI8         | 8    | 1+  |          |

## RGBA color with alpha record

<a name="rgba">RGBA</a> 型は 赤,緑,青,透明度を 8 x 4 = 32 bit で表現します

| field         | type        | bits | SWF |          |
|---------------|-------------|------|-----|----------|
| Red           | UI8         | 8    | 1+  |          |
| Green         | UI8         | 8    | 1+  |          |
| Blue          | UI8         | 8    | 1+  |          |
| Alpha         | UI8         | 8    | 1+  | 0から255, 0で完全な透明 |

## ARGB color with alpha record

<a name="argb">ARGB</a> 型は 透明度, 赤, 緑, 青 を8 x 4 = 32 bit で表現します

| field         | type        | bits | SWF |          |
|---------------|-------------|------|-----|----------|
| Alpha         | UI8         | 8    | 1+  | 0から255, 0で完全な透明 |
| Red           | UI8         | 8    | 1+  |          |
| Green         | UI8         | 8    | 1+  |          |
| Blue          | UI8         | 8    | 1+  |          |

## Rectangle record

<a name="rect">RECT</a>構造体は、矩形を表現します

| field         | type        | bits  | SWF |           |
|---------------|-------------|-------|-----|-----------|
| Nbits         | UB[5]       | 5     | 1+  | Xmin, Xmax, Ymin, Ymax のビット数 |
| Xmin          | SB[Nbits]   | Nbits | 1+  | twips     |
| Xmax          | SB[Nbits]   | Nbits | 1+  | twips     |
| Ymin          | SB[Nbits]   | Nbits | 1+  | twips     |
| Ymax          | SB[Nbits]   | Nbits | 1+  | twips     |

- RECT は矩形の位置とサイズを最小のビット数で表現するための工夫が施されており、Nbits にフィールド長が格納されています
    - Xmin, Xmax, Ymin, Ymax は signed byte なので最上位1bit が符号ビットになります
    - Nbits = 11 なら Xmin, Xmax, Ymin, Ymax を格納するために必要な領域は 11 x 4 = 44 bit です
        - 11 = 1 bit(符号) + 10 bit(データ)
- [Using bit values](#using-bit-values) も参照してください

## Matrix record

<a name="matrix">MATRIX</a>型はグラフィックオブジェクトの変形情報を格納します

| field         | type               | bits             | SWF |          |
|---------------|--------------------|------------------|-----|----------|
| HasScale      | UB[1]              | 1                | 1+  | scale するなら 1 |
| NScaleBits    | UB[5]              | 5 or 0           | 1+  |  |
| ScaleX        | FB[HasScale]       | HasScale or 0    | 1+  |  |
| ScaleY        | FB[HasScale]       | HasScale or 0    | 1+  |  |
| HasRotate     | UB[1]              | 1                | 1+  | rotate/skew するなら 1 |
| NRotateBits   | UB[5]              | 5 or 0           | 1+  |  |
| RotateSkew0   | FB[NRotateBits]    | NRotateBits or 0 | 1+  |  |
| RotateSkew1   | FB[NRotateBits]    | NRotateBits or 0 | 1+  |  |
| NTranslateBits| UB[5]              | 5                | 1+  | translate |
| TranslateX    | SB[NTranslateBits] | NTranslateBits   | 1+  | twips |
| TranslateY    | SB[NTranslateBits] | NTranslateBits   | 1+  | twips |

- ScaleX, ScaleY, RotateSkew0, RotateSkew1 は 16.16 の[FIEXED](#fixed)型です
    - TODO: 実例をここに
- MATRIX は translate だけが必要とされるケースに対して最適化されています
    - HasScale が 0 なら NScaleBits, ScaleX, ScaleY フィールドは存在しません
    - HasRotate が 0 なら NRotateBits, RotateSkew0, RotateSkew1 フィールドは存在しません

MATRIX は、2 x 3 の matrix にマッピングされます

```
ScaleX      RotateSkew0
RotateSkew1 ScaleY
TranslateX  TranslateY
```

以下の順番で計算を行います

```
var x2 = x * ScaleX      + y * RotateSkew1 + TranslateX;
var y2 = x * RotateSkew0 + y * ScaleY      + TranslateY;
```

## Color transform record
## Color transform with alpha

<a name="cxform">CXFORM</a>型はグラフィックオブジェクトの色の加算と乗算の情報を格納しています。  
<a name="cxformwithalpha">CXFORMWITHALPHA</a>型は CXFORM にアルファチャネルを拡張したものです


| field         | type           | bits | SWF |          |
|---------------|----------------|------|-----|----------|
| HasAddTerms   | UB[1]          |   1  | 1+  | 加算するなら1 |
| HasMultTerms  | UB[1]          |   1  | 1+  | 乗算するなら1 |
| Nbits         | UB[4]          |   4  | 1+  |          |
| RedMultTerm   | SB[Nbits] or 0 | 赤の乗算値 | 1+  |   |
| GreenMultTerm | SB[Nbits] or 0 | 緑の乗算値 | 1+  |   |
| BlueMultTerm  | SB[Nbits] or 0 | 青の乗算値 | 1+  |   |
| AlphaMultTerm | SB[Nbits] or 0 | 透明度の乗算値 | 1+  | CXFORMWITHALPHA のみ存在する |
| RedAddTerm    | SB[Nbits] or 0 | 赤の加算値 | 1+  |   |
| GreenAddTerm  | SB[Nbits] or 0 | 緑の加算値 | 1+  |   |
| BlueAddTerm   | SB[Nbits] or 0 | 緑の加算値 | 1+  |   |
| AlphaAddTerm  | SB[Nbits] or 0 | 透明度の乗算値 | 1+  | CXFORMWITHALPHA のみ存在する |

- 色の乗算は 赤,緑,青,透明度 のそれぞれに8.8 形式の固定小数の値を掛けます
    - 8.8形式における固定小数 1.0 は 0x100 になる (TODO: 意味??。実例をここに追加する)
    - TODO:  [FIXED8](#fixed8)型とは違う???

```
var r2 = (r * RedMultTerm)   / 256;
var g2 = (g * GreenMultTerm) / 256;
var b2 = (b * BlueMultTerm)  / 256;
var a2 = (a * AlphaMultTerm) / 256; // CXFORMWITHALPHA のみ
```

- 色の加算は 赤,緑,青,透明度 のそれぞれに正の数または負の数の値を足し算します
    - 結果が 255 を超えた場合は、255 に丸めます
    - 結果が 0 以下になる場合は、0 に丸めます

```
var r2 = Math.max(0, Math.min(r + RedAddTerm,   255));
var g2 = Math.max(0, Math.min(g + GreenAddTerm, 255));
var b2 = Math.max(0, Math.min(b + BlueAddTerm,  255));
var a2 = Math.max(0, Math.min(a + AlphaAddTerm, 255)); // CXFORMWITHALPHA のみ
```

- 色の乗算と加算を行う場合は、先に乗算を行い、後から加算を行います

```
var r2 = Math.max(0, Math.min(((r * RedMultTerm)   / 256) + RedAddTerm,   255));
var g2 = Math.max(0, Math.min(((g * GreenMultTerm) / 256) + GreenAddTerm, 255));
var b2 = Math.max(0, Math.min(((b * BlueMultTerm)  / 256) + BlueAddTerm,  255));
var a2 = Math.max(0, Math.min(((a * AlphaMultTerm) / 256) + AlphaAddTerm, 255));
```

- CXFORM および CXFORMWITHALPHA はバイト境界でパディングされている必要があります (MUST)


[UNSPEC]: ./SWFNote#unspec
[UNKNOWN]: ./SWFNote#unknown
[CONFIRM]: ./SWFNote#confirm

