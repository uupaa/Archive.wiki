# SWF 4 Action Model

## SWF 4 Action

式の評価器はスタックベースです。
計算の命令には ActionAddm ActionSubtract, ActionMultiply, ActionDivide があります。
Flash オーサリングツールは、式をスタック操作に置き換えます。
例えば 1 + x * 3 という式は、次のようなアクションの列で表現されます。

```
ActionPush "x"
ActionGetVariable
ActionPush "3"
ActionMultiply
ActionPush "1"
ActionAdd
```
この式の結果は、スタックに積まれます。

(注)
スタック上の数値を含む全てのデータは、文字列としてスタックに積まれます。
上の例では、数値の 3 と 1 が、文字列の "3" と "1" としてスタックにプッシュされます。

### プログラムカウンタ

Flash Player の現在の実行ポイントはプログラムカウンタ (PC) と呼ばれます。
この PC の値は、現在実行中のアクションの次のアクションのアドレスを指します。
フロー制御には ActionJump を使い、 PC の値を入れ替えます。
これらのアクションは、アセンブラの条件分岐命令や、他の言語でよくある goto 命令に似ています。
例えば、 ActionJump は Flash Player に新しいジャンプ先をアクションシーケンスで伝えます。新しい PC の値は現在の PC からのオフセットで指定します。オフセットはプラスの方向に限らず、マイナスの値になることもありえます。
Flash Player はこれにより、アクションシーケンスを前方または後方にジャンプします。

## SWF 4 Action

| Action Type       | Action Name               | SWF |
|-------------------|---------------------------|-----|
| 算術演算          | [ActionAdd][]             | 4+  |
|                   | [ActionDivide][]          | 4+  |
|                   | [ActionMultiply][]        | 4+  |
|                   | [ActionSubtract][]        | 4+  |
| 数値比較          | [ActionEquals][]          | 4+  |
|                   | [ActionLess][]            | 4+  |
| 論理演算          | [ActionAnd][]             | 4+  |
|                   | [ActionNot][]             | 4+  |
|                   | [ActionOr][]              | 4+  |
| 文字列操作        | [ActionStringAdd][]       | 4+  |
|                   | [ActionStringEquals][]    | 4+  |
|                   | [ActionStringExtract][]   | 4+  |
|                   | [ActionStringLength][]    | 4+  |
|                   | [ActionMBStringExtract][] | 4+  |
|                   | [ActionMBStringLength][]  | 4+  |
|                   | [ActionStringLess][]      | 4+  |
| スタック操作      | [ActionPop][]             | 4+  |
|                   | [ActionPush][]            | 4+  |
| 型変換            | [ActionAsciiToChar][]     | 4+  |
|                   | [ActionCharToAscii][]     | 4+  |
|                   | [ActionToInteger][]       | 4+  |
|                   | [ActionMBAsciiToChar][]   | 4+  |
|                   | [ActionMBCharToAscii][]   | 4+  |
| フロー制御        | [ActionCall][]            | 4+  |
|                   | [ActionIf][]              | 4+  |
|                   | [ActionJump][]            | 4+  |
| 変数              | [ActionGetVariable][]     | 4+  |
|                   | [ActionSetVariable][]     | 4+  |
| ムービー制御      | [ActionGetURL2][]         | 4+  |
|                   | [ActionGetProperty][]     | 4+  |
|                   | [ActionGotoFrame2][]      | 4+  |
|                   | [ActionRemoveSprite][]    | 4+  |
|                   | [ActionSetProperty][]     | 4+  |
|                   | [ActionSetTarget2][]      | 4+  |
|                   | [ActionStartDrag][]       | 4+  |
|                   | [ActionWaitForFrame2][]   | 4+  |
|                   | [ActionCloneSprite][]     | 4+  |
|                   | [ActionEndDrag][]         | 4+  |
| ユーティリティ    | [ActionGetTime][]         | 4+  |
|                   | [ActionRandomNumber][]    | 4+  |
|                   | [ActionTrace][]           | 4+  |

## Stack operations

### ActionPush

ActionPush 1つ以上の値をスタックにプッシュします。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionPush        | ACTIONRECORDHEADER    | ActionCode = 0x96         | 4+  |
| Type              | UI8                   | 0 = "String" 文字列リテラル             | 4+  |
|                   |                       | 1 = Number 数値リテラル(IEEE754, 32bit) | 4+  |
|                   |                       | 2 = null                  | 5+  |
|                   |                       | 3 = undefined             | 5+  |
|                   |                       | 4 = register              | 5+  |
|                   |                       | 5 = Boolean               | 5+  |
|                   |                       | 6 = double                | 5+  |
|                   |                       | 7 = integer               | 5+  |
|                   |                       | 8 = constant 8            | 5+  |
|                   |                       | 9 = constant 16           | 5+  |
| String            | If Type = 0, STRING   | null 終端文字列           | 4+  |
| Float             | If Type = 1, FLOAT    | 32 bit IEEE 単精度浮動小数点数<br />(リトルエンディアン) | 4+ |
| RegisterNumber    | If Type = 4, UI8      | レジスタ数                | 4+  |
| Boolean           | If Type = 5, UI8      | ブール値                  | 4+  |
| Double            | If Type = 6, DOUBLE   | 64 bit IEEE 倍精度浮動小数点数<br />(リトルエンディアン) | 4+  |
| Integer           | If Type = 7, UI32     | 32 bit 整数 (リトルエンディアン) | 4+  |
| Constant8         | If Type = 8, UI8      | コンスタントプールのインデックス<br />(インデックス < 256)<br />(ActionConstantPool 参照)  | 4+  |
| Constant16        | If Type = 9, UI16     | コンスタントプールのインデックス<br />(インデックス >= 256)<br />(ActionConstantPool 参照) | 4+  |

- Type フィールドで push する値の型を指定する
- PropertyId は FLOAT で push する
- ActionGetProperty と ActionSetProperty は PropertyId を使って名前付きオブジェクトのプロパティにアクセスする
- Type = 4 はレジスタ数の値がプッシュする
    - Flash Player は レジスタを4個まで利用可能
    - ActionDefineFunction2 を使うと256個まで利用可能
- ActionPush の最初のフィールドの ACTIONRECORD の中の Length 値は、 ACTIONRECORD に続く Type と値の総バイトサイズとなる
    - 1つ以上の Type と値のフィールドの組が最初のフィールドに続き、これらを合計したサイズが ACTIONRECORD の Length フィールドにセットされる

### ActionPop

ActionPop は、スタックから値をポップし、スタック上の値を破棄します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionPop         | ACTIONRECORDHEADER    | ActionCode = 0x17         | 4+  |

## Arithmetic operators

算術演算について説明します。

### ActionAdd

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionAdd         | ACTIONRECORDHEADER    | ActionCode = 0x0A         | 4+  |

### ActionSubtract

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionSubtract    | ACTIONRECORDHEADER    | ActionCode = 0x0B         | 4+  |

### ActionMultiply

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionMultiply    | ACTIONRECORDHEADER    | ActionCode = 0x0C         | 4+  |

### ActionDivide

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionDivide      | ACTIONRECORDHEADER    | ActionCode = 0x0D         | 4+  |

ActionAdd, ActionSubtract, ActionMultiply, ActionDivide は以下の動作を行います。

1. 値 A をスタックからポップする。
2. 値 B をスタックからポップする。
3. A と B を浮動小数点数に変換する。数値でない値の場合は 0 とする。
4. A と B の演算結果をスタックにプッシュする
    - ActionAdd は A + B の結果をプッシュする
    - ActionSubtract は B - A の結果をプッシュする
    - ActionMultiply は A * B の結果をプッシュする
    - ActionDivide は B / A の結果をスタックにプッシュする
        - division by zero の扱い
            - SWF 4: A が 0 なら結果は文字列 "#ERROR#" になる
            - SWF 5: A が 0 なら結果は NaN, Infinity, -Infinity のどれかになる

## Numerical comparison

数値比較について説明します。

### ActionEquals

ActionEquals は、 2 つの値が等しいかテストします。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionEquals      | ACTIONRECORDHEADER    | ActionCode = 0x0E         | 4+  |

1. 値 A をスタックからポップする。
2. 値 B をスタックからポップする。
3. A と B を浮動小数点数に変換する。数値でない値の場合は 0 とする。
4. 2 つの値の比較を行う
5. 値が等しい場合、
    - SWF 5+: true をスタックにプッシュします。
    - SWF 4: 1 をスタックにプッシュします。
6. 値が等しくない場合、
    - SWF 5+: false をスタックにプッシュします。
    - SWF 4: 0 をスタックにプッシュします。


### ActionLess

ActionLess は、ある値が他の値より小さいかテストします。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionLess        | ACTIONRECORDHEADER    | ActionCode = 0x0F         | 4+  |

1. 値 A をスタックからポップする
2. 値 B をスタックからポップする
3. A と B を浮動小数点数に変換する。数値でない値の場合は 0 とする。
4. B < A の場合、
    - SWF 5+: true をスタックにプッシュします。
    - SWF 4: 1 をスタックにプッシュします。
5. それ以外の場合
    - SWF 5+: false をスタックにプッシュします。
    - SWF 4: 0 をスタックにプッシュします。


## Logical operators

論理演算について説明します。

### ActionAnd

ActionAnd は 2 つの値の論理積(AND) を実行します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionAnd         | ACTIONRECORDHEADER    | ActionCode = 0x10         | 4+  |

1. 値 A をスタックからポップする
2. 値 B をスタックからポップする
3. A と B を浮動小数点数に変換する。数値でない値の場合は 0 とする。
4. 2 つの値が両方 0 でない場合、
    - SWF 5+: true をスタックにプッシュします。
    - SWF 4: 1 をスタックにプッシュします。
5. 他の場合
    - SWF 5+: false をスタックにプッシュします。
    - SWF 4: 0 をスタックにプッシュします。

### ActionOr

ActionOr は、 2 つの値の論理和(OR) を実行します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionAdd         | ACTIONRECORDHEADER    | ActionCode = 0x11         | 4+  |

1. 値 A をスタックからポップする
2. 値 B をスタックからポップする
3. A と B を浮動小数点数に変換する。数値でない値の場合は 0 とする。
4. 2 つの値のうち、どちらかが 0 でない場合、
    - SWF 5+: true をスタックにプッシュします。
    - SWF 4: 1 をスタックにプッシュします。
5. 他の場合
    - SWF 5+: false をスタックにプッシュします。
    - SWF 4: 0 をスタックにプッシュします。

### ActionNot

ActionNot は、 1 つの値の論理否定(NOT) を実行します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionNot         | ACTIONRECORDHEADER    | ActionCode = 0x12         | 4+  |

1. スタックから値をポップする
2. 値を浮動小数点数に変換する。数値でない値の場合は 0 とする。
3. 値が 0 の場合、
    - SWF 5+: true をスタックにプッシュします。
    - SWF 4: 1 をスタックにプッシュします。
4. 値が 0 以外の場合
    - SWF 5+: false をスタックにプッシュします。
    - SWF 4: 0 をスタックにプッシュします。

> 注意:
> SWF 5 のファイルでは、 ActionNot 命令が引数を Boolean に変換し、結果の値を Boolean としてプッシュします。
> SWF 4 のファイルでは、引数と結果が数値として扱われます。

## String manipulation

### ActionStringEquals

ActionStringEquals は、2 つの文字列が等しいかテストします。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionStringEquals | ACTIONRECORDHEADER    | ActionCode = 0x13         | 4+  |

1. 値 A をスタックからポップする
2. 値 B をスタックからポップする
3. A と B の 2 つの文字列を比較する。 比較時は大文字小文字が区別される。
4. 2 つの文字列が等しい時、
    - SWF 5+: true がスタックにプッシュされる。
    - SWF 4: 1 がスタックにプッシュされる。
5. 等しくない時
    - SWF 5+: false がスタックにプッシュされる。
    - SWF 4: 0 がスタックにプッシュされる。


### ActionStringLength

ActionStringLength は文字列の長さを取得します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionStringLength | ACTIONRECORDHEADER    | ActionCode = 0x14         | 4+  |

1. 文字列をスタックからポップする
2. 文字列の長さを測って、スタックにプッシュする

### ActionStringAdd

ActionStringAdd は 2 つの文字列を連結します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionStringAdd   | ACTIONRECORDHEADER    | ActionCode = 0x21         | 4+  |

1. 値 A をスタックからポップする
2. 値 B をスタックからポップする
3. BA の順番で文字列を連結し、スタックにプッシュする

### ActionStringExtract

ActionStringExtract は、文字列の一部分を取り出します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionStringExtract | ACTIONRECORDHEADER    | ActionCode = 0x15       | 4+  |

1. 数値の count をスタックからポップする
2. 数値の index をスタックからポップする
3. 文字列の string をスタックからポップする
4. string の index から始まる count 文字数分を取り出してスタックにプッシュする (String#substr(index, count))
5. index か count が整数でない場合は結果が空文字列になる

(TODO: index が負の値の場合はどうなる?)


### ActionStringLess

ActionStringLess は、文字列が他の文字列より小さいかテストします。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionStringExtract | ACTIONRECORDHEADER    | ActionCode = 0x29       | 4+  |

1. 値 A をスタックからポップする
2. 値 B をスタックからポップする
3. バイトごとの比較で B < A となる場合
    - SWF 5+: true をスタックにプッシュする
    - SWF 4: 1 をスタックにプッシュする
4. 他の場合
    - SWF 5+: false をスタックにプッシュする
    - SWF 4: 0 をスタックにプッシュする

### ActionMBStringLength

ActionMBStringLength は、マルチバイト文字列の長さを取得します。
2 バイト文字をサポートするシステムでは、 2 バイト文字が 1 文字としてカウントされます。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionMBStringLength | ACTIONRECORDHEADER    | ActionCode = 0x31      | 4+  |

1. 文字列をスタックからポップする
2. 文字列の長さを測ってスタックにプッシュする。

### ActionMBStringExtract

ActionMBStringExtract は、マルチバイト文字列の長さを取得します。
2 バイト文字をサポートするシステムでは、 2 バイト文字が 1 文字としてカウントされます。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionMBStringExtract | ACTIONRECORDHEADER    | ActionCode = 0x35      | 4+  |

1. 数値の count をスタックからポップする
2. 数値の index をスタックからポップする
3. 文字列の string をスタックからポップする
4. string の、 index から始まる count 文字数分を取り出してスタックにプッシュする
5. index か count が整数でない場合は結果が空文字列になる


## Type conversion

型変換について説明します。

### ActionToInteger

ActionToInteger は、 1 つの値を整数型に変換します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionToInteger   | ACTIONRECORDHEADER    | ActionCode = 0x18         | 4+  |

1. スタックから値を 1 つポップします。
2. 値を数値に変換します。
3. 小数点以降の数字を破棄し、残りを結果の整数とします。
4. 結果の整数をスタックにプッシュします。

### ActionCharToAscii

ActionCharToAscii は、 文字を ASCII コードに変換します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionCharToAscii | ACTIONRECORDHEADER    | ActionCode = 0x32         | 4+  |

1. スタックから値を 1 つポップします。
2. 最初の文字の値を、数値の ASCII 文字コードに変換します。
3. 結果の文字コードをスタックにプッシュします。

### ActionAsciiToChar

ActionAsciiToChar は、 文字コードの値を ASCII 文字に変換します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionAsciiToChar | ACTIONRECORDHEADER    | ActionCode = 0x33         | 4+  |

1. スタックから値を 1 つポップします。
2. 数値の値から ASCII 文字に変換します。
3.  結果の文字をスタックにプッシュします。

### ActionMBCharToAscii

ActionMBCharToAscii は、 マルチバイト文字を文字コードに変換します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionMBCharToAscii | ACTIONRECORDHEADER    | ActionCode = 0x36       | 4+  |

1. スタックから値を 1 つポップします。
2. 最初の文字の値を、数値の文字コードに変換します。
3. 最初の文字が 2 バイト文字の一部だった場合、16 bit 幅で文字が構成されます。
4. 最初のバイトが上位バイト、 2 番目のバイトが下位バイトとして扱われます。
5. 結果の文字コードをスタックにプッシュします。

### ActionMBAsciiToChar

ActionMBAsciiToChar は、 文字コードの値をマルチバイト文字に変換します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionMBAsciiToChar | ACTIONRECORDHEADER    | ActionCode = 0x37       | 4+  |

1. スタックから値を 1 つポップします。
2. 数値の値から文字に変換します。
3. 文字が 16 bit 値 (>= 256) の場合、 2 バイト文字になります。
4. 最初のバイトが上位バイト、 2 番目のバイトが下位バイトとして扱われます。
5. 結果の文字をスタックにプッシュします。

## Control flow

フロー制御について説明します。

### ActionJump

ActionJump は、無条件分岐を作成します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionJump        | ACTIONRECORDHEADER    | ActionCode = 0x99         | 4+  |
| BranchOffset      | SI16                  | オフセット                | 4+  |


ActionJump は BranchOffset フィールドのバイト数をプログラムカウンタに加算します。
オフセットは符号付きの値です。分岐は –32,768 バイトから 32,767 バイトの範囲で行われます。
オフセット 0 は、 ActionJump アクションのすぐ次のアクションを指します。

### ActionIf

ActionIf は、条件テスト付きの分岐を作成します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionIf          | ACTIONRECORDHEADER    | ActionCode = 0x9D         | 4+  |
| BranchOffset      | SI16                  | オフセット                | 4+  |

1.  数値の Condition をスタックから取得します。
2.  Condition を Boolean に変換します。
3.  Condition が true かどうかテストします。
4.  Condition が true の時、 BranchOffset フィールドのバイト数をプログラムカウンタに加算します。

> (注) SWF 4 ファイルを再生中の時は、 ''Condition'' は Boolean に変換されません。
> true ではないことの代わりに 0 と比較されます。

オフセットは符号付きの値です。分岐は –32,768 バイトから 32,767 バイトの範囲で行われます。
オフセット 0 は、 ActionIf アクションのすぐ次のアクションを指します。

### ActionCall

ActionCall は、サブルーチンを呼び出します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionCall       | ACTIONRECORDHEADER    | ActionCode = 0x9E          | 4+  |


1. 値をスタックからポップします。
    - この値は、フレームラベルにマッチする文字列か、もしくはフレーム番号を指す数値になります。
    - ムービークリップ中の、これから呼ばれるフレームを識別するための文字列は接頭辞を使うことができます。
2. フレームの場所を見つけられた時は、目的のフレームに含まれるアクションを実行します。
    - 目的のフレームのアクションを実行した後は、 ActionCall 命令の後からまた実行が再開されます。
3. フレームが見つからなかった時は何も行いません。

## Variables

変数について説明します。

### ActionGetVariable

ActionGetVariable は、変数の値を取得します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionGetVariable | ACTIONRECORDHEADER    | ActionCode = 0x1C         | 4+  |

1. スタックから文字列で名前をポップする。この名前は、取得する変数の名前。
2. 変数の値をスタックにプッシュする。

他の実行コンテキスト中の変数は、変数名にターゲットパスとコロンからなる接頭辞を付けて参照します。
例えば /A/B:FOO は、 /A/B にあるムービークリップの変数 FOO を参照します。

(TODO: 確認。AS2 からは a.b.c でやってなかったっけか?)


### ActionSetVariable

ActionSetVariable は、変数の値を設定します。


| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionSetVariable | ACTIONRECORDHEADER    | ActionCode = 0x1D         | 4+  |

1. スタックから値をポップする
2. 設定する変数名を表す名前をスタックからポップする
3. 現在の実行コンテキストにある変数名に値をセットします。

他の実行コンテキスト中の変数は、変数名にターゲットパスとコロンからなる接頭辞を付けて参照します。
例えば /A/B:FOO は、 /A/B にあるムービークリップの変数 FOO を参照します。

(TODO: 確認。AS2 からは a.b.c でやってなかったっけか?)

## Movie controle

ムービー制御について説明します。

### ActionGetURL2

ActionGetURL2 は、スタックを使ってURLを取得します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionGetURL2     | ACTIONRECORDHEADER    | ActionCode = 0x9A         | 4+  |
| SendVarsMethod    | UB[2]                 | 0 = None; 1 = GET 2 = POST | 4+ |
| Reserved          | UB[4]                 | Always 0                  |  4+ |
| LoadTargetFlag    | UB[1]                 | 0 = Target is a browser window, 1 = Target is a path to a sprite | 4+ |
| LoadVariablesFlag | UB[1]                 | 0 = No variables to load, 1 = Load variables | 4+ |

1. スタックから値をポップする
    - LoadTargetFlag が 0 ならターゲットはwindowです。The target can be an empty string to indicate the current window.
    - LoadTargetFlag が 1 ならターゲットはスプライトのパスです。パスはスラッシュとドットシンタックスを使う事ができます。
2. スタックからURLをポップします。URL は取得するURLです。
3. SendVarsMethod は、HTTP の method を指定します
    - SendVarsMethod が 0 ならフォームからのリクエストではないためムービークリップの変数を符号化せずに送信します
    - SendVarsMethod が 1 なら "GET" リクエストです
    - SendVarsMethod が 2 なら "POST"リクエストです
4. SendVarsMethod が 1 か 2 なら movie clip の変数を x-www-form-urlencoded でエンコードして送信します

LoadVariablesFlag が1 なら、
サーバは、var1=value1&var2=value2&...&varx=valuex 形式のフォーマットを期待している。
この応答は、ActionScriptの変数を移入するのではなく、文書を表示するために使用される。

LoadTargetFlag が LoadVariablesFlagなしで指定されている場合は、
サーバーは、application/x-shockwave-flash のMIMEタイプと、SWFファイルで構成体で応答することが期待されている。
この応答は、指定されたスプライトにサブファイルをロードするのではなく、HTML文書を表示するために使用される。

### ActionGotoFrame2

ActionGotoFrame2 は、スタックを使って frame の移動を行います。


| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionGotoFrame2  | ACTIONRECORDHEADER    | ActionCode = 0x9F         | 4+  |
| Reserved          | UB[4]                 | Always 0                  | 4+  |
| SceneBiasFlag     | UB[1]                 | Scene bias flag           | 4+  |
| Play flag         | UB[1]                 | 0 = Go to frame and stop, 1 = Go to frame and play | 4+  |
| SceneBias         | If SceneBiasFlag = 1, UI16 | Number to be added to frame determined by stack argument | 4+  |

1. スタックから値をポップする
    - frame が数値の場合は n は、現在のフレームから n 個目のムービークリップを表示する
    - frame が文字列ならフレームラベルをカレントムービークリップから探して表示する。ラベルが存在しない場合は、アクションを無視する
2. フレームまたは番号のいずれかが、ターゲットパスで始まる例えば、/MovieClip:3 /MovieClip:FrameLabel
3. プレイフラグが1なら、フレームを表示した後も再生を続けます。0ならフレームを表示して停止します。


### ActionSetTarget2

ActionSetTarget2 は、スタックを使ってカレントコンテキストを設定します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionSetTarget2  | ACTIONRECORDHEADER    | ActionCode = 0x20         | 4+  |

ActionSetTarget2 pops the target off the stack and makes it the current active context.
This action behaves exactly like ActionSetTarget but is stack based to enable the target path to be the result of expression evaluation.

### ActionGetProperty

ActionGetProperty は、ファイルのプロパティを取得します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionGetProperty | ACTIONRECORDHEADER    | ActionCode = 0x22         | 4+  |

ActionGetProperty does the following:

1. Pops index off the stack.
2. Pops target off the stack.
3. Retrieves the value of the property enumerated as index from the movie clip with target path target and pushes the value to the stack.

The following table lists property index values.

| Property          | Value | SWF |
|-------------------|-------|-----|
| _X                | 0     | 4+  |
| _Y                | 1     | 4+  |
| _xscale           | 2     | 4+  |
| _yscale           | 3     | 4+  |
| _currentframe     | 4     | 4+  |
| _totalframes      | 5     | 4+  |
| _alpha            | 6     | 4+  |
| _visible          | 7     | 4+  |
| _width            | 8     | 4+  |
| _height           | 9     | 4+  |
| _rotation         | 10    | 4+  |
| _target           | 11    | 4+  |
| _framesloaded     | 12    | 4+  |
| _name             | 13    | 4+  |
| _droptarget       | 14    | 4+  |
| _url              | 15    | 4+  |
| _highquality      | 16    | 4+  |
| _focusrect        | 17    | 4+  |
| _soundbuftime     | 18    | 4+  |
| _quality          | 19    | 5+  |
| _xmouse           | 20    | 5+  |
| _ymouse           | 21    | 5+  |

### ActionSetProperty

ActionSetProperty は、ファイルのプロパティを設定します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionSetProperty | ACTIONRECORDHEADER    | ActionCode = 0x23         | 4+  |

ActionSetProperty does the following:

1. Pops a value off the stack.
2. Pops an index off the stack.
3. Pops a target off the stack.
4. Sets the property enumerated as index in the movie clip with the target path target to the value value.

### ActionCloneSprite

ActionCloneSprite は、スプライトのクローンを作成します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionCloneSprite | ACTIONRECORDHEADER    | ActionCode = 0x24         | 4+  |

ActionCloneSprite does the following:

1. Pops a depth off the stack.
2. Pops a target off the stack.
3. Pops a source off the stack.
4. Duplicates the movie clip source, giving the new instance the name target, at z-order depth


### ActionRemoveSprite

ActionRemoveSprite は、クローンしたスプライトを削除します。

| filed              | type                  |                           | SWF |
|--------------------|-----------------------|---------------------------|-----|
| ActionRemoveSprite | ACTIONRECORDHEADER    | ActionCode = 0x25         | 4+  |

ActionRemoveSprite does the following:
1. Pops a target off the stack.
2. Removes the clone movie clip that the target path target identifies.

### ActionStartDrag

ActionStartDrag は、MovieClip の上でドラッグを開始します。

| filed              | type                  |                           | SWF |
|--------------------|-----------------------|---------------------------|-----|
| ActionStartDrag    | ACTIONRECORDHEADER    | ActionCode = 0x27         | 4+  |

ActionStartDrag does the following:

1. Pops a target off the stack; target identifies the movie clip to be dragged.
2. Pops lockcenter off the stack.
    If lockcenter evaluates to a nonzero value, the center of the dragged movie clip is locked to the mouse position.
    Otherwise, the movie clip moves relative to the mouse position when the drag started.
3. Pops constrain off the stack.
4. If constrain evaluates to a nonzero value:
    - Pops y2 off the stack.
    - Pops x2 off the stack.
    - Pops y1 off the stack.
    - Pops x1 off the stack.

### ActionEndDrag

ActionEndDrag は、進行中のドラッグ操作を終了させます。

| filed              | type                  |                           | SWF |
|--------------------|-----------------------|---------------------------|-----|
| ActionEndDrag      | ACTIONRECORDHEADER    | ActionCode = 0x28         | 4+  |

### ActionWaitForFrame2

ActionWaitForFrame2 は、フレームがロードされるまで待ちます。

| filed              | type                  |                           | SWF |
|--------------------|-----------------------|---------------------------|-----|
| ActionWaitForFrame2 | ACTIONRECORDHEADER    | ActionCode = 0x8D; Length is always 1 | 4+  |

ActionWaitForFrame2 does the following:

1. Pops a frame off the stack.
2. If the frame is loaded, skip the next n actions that follow the current action, where n is indicated by SkipCount.

The frame is evaluated in the same way as ActionGotoFrame2.

## Utilities

### ActionTrace

ActionTrace は、デバッグ用の文字列を出力します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionTrace       | ACTIONRECORDHEADER    | ActionCode = 0x26         | 4+  |


1. 値をスタックからポップする
2. Flash オーサリングツールの "ムービーのテスト" モードの場合、 ActionTrace はポップした値をデバッグウインドウに追加する
    - (デバッグレベルが "None" でない時)

Flash Player では何も起こりません。

### ActionGetTime

ActionGetTime は、 Flash Player が起動してからの時間をミリ秒単位で報告します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionGetTime     | ACTIONRECORDHEADER    | ActionCode = 0x34         | 4+  |

1. Flash Player が起動してからの時間を、ミリ秒単位の整数の値で取得する
2. 値をスタックにプッシュする


### ActionRandomNumber

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionRandomNumber | ACTIONRECORDHEADER    | ActionCode = 0x30         | 4+  |

1. maximum をスタックからポップする
2. 最小値 0 、最大値 (maximum - 1) の範囲で、整数の乱数を生成する
3. 生成された値をスタックにプッシュする


(TODO: 確認。"maximum" とは? 予めスタックに積まれている値を意味しているのか?)

## ActionFSCommand2

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionFSCommand2  | ACTIONRECORDHEADER    | ActionCode = 0x2D         | 4+  |
| TODO              |                       |                           |     |


fscommand2(command:String, param1:String, ... param2:String):void

1. 引数の数だけ count を pop (int)
2. command名 を pop (string)
3. 引数の値を count 個だけ pop (string1, ... stringN)
4. command を 取り出した引数で実行し結果を push


## フレームレンダリング

1. MCの更新処理
    - rootから再帰的に行う
2. ディスプレイリストから削除するオブジェクトを削除
    - RemoveObject
3. child MC を再帰的に更新
    - addされた順で更新する
4. アクションをキューに追加する
5. ディスプレイリストに追加するオブジェクトを追加し、更新する
    - PlaceObject
6. アクションを実行する
7. 深度順にレンダリングする


