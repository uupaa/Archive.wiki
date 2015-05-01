# SWF 5 Action Model

## SWF 5 Action

SWF 5 は、 SWF 4 と似ています。
追加された新しい型変換、数学とスタック操作のアクションにより、 ActionScript の機能を大幅に拡張します。


| Action Type            | Action Name               | SWF |
|------------------------|---------------------------|-----|
| スクリプトオブジェクト | [ActionCallFunction][]    | 5+  |
|                        | [ActionCallMethod][]      | 5+  |
|                        | [ActionConstantPool][]    | 5+  |
|                        | [ActionDefineFunction][]  | 5+  |
|                        | [ActionDefineLocal][]     | 5+  |
|                        | [ActionDefineLocal2][]    | 5+  |
|                        | [ActionDelete][]          | 5+  |
|                        | [ActionDelete2][]         | 5+  |
|                        | [ActionEnumerate][]       | 5+  |
|                        | [ActionEquals2][]         | 5+  |
|                        | [ActionGetMember][]       | 5+  |
|                        | [ActionInitArray][]       | 5+  |
|                        | [ActionInitObject][]      | 5+  |
|                        | [ActionNewMethod][]       | 5+  |
|                        | [ActionNewObject][]       | 5+  |
|                        | [ActionSetMember][]       | 5+  |
|                        | [ActionTargetPath][]      | 5+  |
|                        | [ActionWith][]            | 5+  |
| 型                     | [ActionToNumber][]        | 5+  |
|                        | [ActionToString][]        | 5+  |
|                        | [ActionTypeOf][]          | 5+  |
| 数学                   | [ActionAdd2][]            | 5+  |
|                        | [ActionLess2][]           | 5+  |
|                        | [ActionModulo][]          | 5+  |
| スタック操作           | [ActionBitAnd][]          | 5+  |
|                        | [ActionBitLShift][]       | 5+  |
|                        | [ActionBitOr][]           | 5+  |
|                        | [ActionBitRShift][]       | 5+  |
|                        | [ActionBitURShift][]      | 5+  |
|                        | [ActionBitXor][]          | 5+  |
|                        | [ActionDecrement][]       | 5+  |
|                        | [ActionIncrement][]       | 5+  |
|                        | [ActionPush][]            | 5+  |
|                        | [ActionPushDuplicate][]   | 5+  |
|                        | [ActionReturn][]          | 5+  |
|                        | [ActionStackSwap][]       | 5+  |
|                        | [ActionStoreRegister][]   | 5+  |


## ScriptObject Action

全ての呼び出しアクション (ActionCallMethod, ActionNewMethod, ActionNewObject, ActionCallFunction) と初期化アクション (ActionInitObject, ActionInitArray) は、引数が逆の順序でスタックに積まれます。右端の引数が最初に詰まれ、左端の引数が最後に積まれます。
これにより、引数の使用時には順序通りにポップされます。

### ActionCallFunction

ActionCallFunction は、関数を実行します。
これには ActionScript の組み込み関数 (parseInt のような) と、ユーザ定義関数、ネイティブ関数が含まれます。
より詳しい情報は ActionNewObject をご覧ください。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionCallFunction| ACTIONRECORDHEADER    | ActionCode = 0x3D         | 5+  |

1. 関数名 (String) をスタックからポップする
2. numArgs (int) をスタックからポップする
3. 引数をスタックからポップする
4. 引数を渡して、関数を呼び出す
5. 関数の戻り値をスタックにプッシュする
    - 戻り値が無い場合 (関数が return ステートメントを持たない場合)、 push undefined メッセージがコンパイラにより生成され、スタックにプッシュされます。
    - undefined の戻り値はスタックから取り除かれる必要があります。

### ActionCallMethod

ActionCallMethod は ActionNewMethod のように、メソッド (関数) をスタックにプッシュします。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionCallMethod  | ACTIONRECORDHEADER    | ActionCode = 0x52         | 5+  |

名前付きのメソッドが存在する場合、 ActionCallMethod は次のことを行います。

1. メソッドの名前をスタックからポップする
    - メソッド名が空文字列か undefined の場合、 object はメソッドのコンテナオブジェクトではなく、関数オブジェクト (function object) になります。

    ```
    例えば、 CallMethod が object => obj と空文字のメソッド名で呼び出された場合、次の構文と同等の意味になります。
    obj();
    メソッド名に foo が指定された時は、
    obj.foo();
    と同等の意味になります。
    ```

2. ScriptObject の object をスタックからポップする
3. 引数の数 args をスタックからポップする
4. 引数をスタックからポップする
5. 引数を渡して、メソッドを呼び出す
6. メソッドか関数の戻り値をスタックにプッシュする
    - 戻り値が無い場合 (関数が return ステートメントを持たない場合)、 push undefined メッセージがコンパイラにより生成され、スタックにプッシュされます。
    - undefined の戻り値はスタックから取り除かれる必要があります。

### ActionConstantPool

ActionConstantPool は、新しいコンスタントプールを作成します。
古いコンスタントプールが存在する時は上書きされます。

(TODO: コンスタントプール??)


| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionConstantPool | ACTIONRECORDHEADER    | ActionCode = 0x88        | 5+  |
| Count             | UI16                  | 次に続く定数の数          | 5+  |
| ConstantPool      | STRING[Count]         | 文字列定数                | 5+  |

### ActionDefineFunction

(注)
ActionDefineFunction は SWF 7 以降では滅多に使用されません。
これは ActionDefineFunction2 に置き換えられました。
ActionDefineFunction は、与えられた名前と本体サイズで関数を定義します。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionDefineFunction | ACTIONRECORDHEADER    | ActionCode = 0x9B      | 5+  |
| FunctionName      | STRING                | 関数名 (空の場合、匿名関数) | 5+ |
| NumParams         | UI16                  | パラメータの数 | 5+ |
| param 1           | STRING                | パラメータ名 1 | 5+ |
| param 2           | STRING                | パラメータ名 2 | 5+ |
|   :               |                       |                |    |
| param N           | STRING                | パラメータ名 N | 5+ |
| codeSize          | UI16                  | 続くコードのバイト数 | 5+ |

ActionDefineFunction は FunctionName, NumParams, [param1, param2, …,
param N], codeSize の順でパースされます。
ActionDefineFunction は、次のことを行います。

1. アクションタグから関数名をパースする
2. タグのパラメータをスキップする
3. タグからコードサイズをパースする
    - DefineFunction タグの後には、 codeSize で指定されたバイト数のアクションデータが続きます。これは、関数の本体になります。
4.  関数用のコードを得る

ActionDefineFunction は、次の方法で使用することができます。

#### 使用法 1

匿名関数をスタックにプッシュします。
この関数は 関数リテラル で、命令文の代わりに式で表現されます。
匿名関数は次のような ActionScript で定義されます。

`area = (function () {return Math.PI * radius *radius;})(5);`

#### 使用法 2

指定された FunctionName と関数定義により変数をセットします。
こちらは、より慣例的な方法で次のような ActionScript で定義されます。

```js
function Circle(radius) {
　this.radius = radius;
　this.area = Math.PI * radius * radius;
}
```

### ActionDefineLocal

ActionDefineLocal は、ローカル変数の定義と値の設定を行います。
変数が既に存在する場合は、新しいもので置き換えられます。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionDefineLocal | ACTIONRECORDHEADER    | ActionCode = 0x3C         | 5+  |

1. 値 (value) をスタックからポップする
2. 名前 (name) をスタックからポップする

### ActionDefineLocal2

ActionDefineLocal2 は、ローカル変数を定義しますが値をセットしません。
変数が既に存在する場合は何も行いません。
ローカル変数の初期値は undefined になります。


| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionDefineLocal2 | ACTIONRECORDHEADER    | ActionCode = 0x41        | 5+  |

1. 名前 (name) をスタックからポップする

### ActionDelete

ActionDelete は名前付きのプロパティを ScriptObject から削除します。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionDelete      | ACTIONRECORDHEADER    | ActionCode = 0x3A         | 5+  |

1. 削除するプロパティの名前をスタックからポップする
2. プロパティを削除するオブジェクトをスタックからポップする

### ActionDelete2

ActionDelete2 は名前付きのプロパティを削除します。
Flash Player は最初、現在のスコープでプロパティを探します。
見つけられなかった場合、より大きいスコープへと範囲を広げてプロパティを探します。


| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionDelete2     | ACTIONRECORDHEADER    | ActionCode = 0x3B         | 5+  |

1. 削除するプロパティの名前をスタックからポップする

### ActionEnumerate

ActionEnumerate は、 ActionScript オブジェクトの全ての "スロット" の名前を取得します。
オブジェクト obj の、全ての名前を表す記号を X とすると、 obj.X のような形式で表されるものを検索します。
ActionEnumerate は、 ActionScript の for .. in 文の実装に使われます。


> (注)
> 特別なスロット名は省略されます。
> 特別な名前のリストは、 ECMA-262 標準の、 DontEnum の項目を調べてみてください。

- リンク
    - [Under Translation of ECMA-262 3rd Edition](http://www2u.biglobe.ne.jp/~oz-07ams/prog/ecma262r3/)
        - 8 型 (Types)
            - http://www2u.biglobe.ne.jp/~oz-07ams/prog/ecma262r3/8_Types.html#section-8.6


| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionEnumerate   | ACTIONRECORDHEADER    | ActionCode = 0x46         | 5+  |

1. オブジェクト変数の名前 (スラッシュ区切りかドット区切りで表される) をスタックからポップする
2. スロット名のリストの終わりを指すために、 null 値をスタックにプッシュする
3. それぞれのスロット名 (文字列) をスタックにプッシュする

> (注)
> プッシュする順番は未定義です。

### ActionEquals2
ActionEquals2 は ActionEquals と似ていますが、 ActionEquals2 は型を区別します。
等価比較アルゴリズムは ECMA-262 Section 11.9.3 を使用します。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionEquals2     | ACTIONRECORDHEADER    | ActionCode = 0x49         | 5+  |

1. arg1 をスタックからポップする
2. arg2 をスタックからポップする
3. 戻り値をスタックにプッシュする

### ActionGetMember
ActionGetMember は、名前付きプロパティをオブジェクトから検索し、そのプロパティの値をスタックにプッシュします。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionGetMember   | ACTIONRECORDHEADER    | ActionCode = 0x4E         | 5+  |

1. メンバ関数の名前 name をスタックからポップする
2. ScriptObject object をスタックからポップする
3. プロパティの値をスタックにプッシュする

> 例えば、オブジェクト obj のプロパティ foo に次のように値が割り当てられた時、
`obj.foo = 3;`

ActionGetMember の object を obj に、 name に foo を指定すると、スタックに 3 をプッシュします。
指定されたプロパティが存在しない時は、 undefined をスタックにプッシュします。

object パラメータは Object 型にする必要はありません。
object パラメータが number, Boolean, string のようなプリミティブ型の場合は、一時的なラッパーオブジェクト Number, Boolean, String へと自動的に変換されます。
これにより、ラッパーオブジェクトのメソッドが、プリミティブ型に対してでも呼び出すことができます。
例えば次の例は、 5 と表示されます。

```js
var x = "Hello";
trace (x.length);
```

この例の変数 x には、プリミティブ文字列 "Hello" が代入されています。
x は、 String 型のラッパーオブジェクトに一時的にラップされ、その上で length プロパティを取得します。

### ActionInitArray

ActionInitArray は ActionInitObject と同様に、 ScriptObject 内の配列の初期化を行います。
新しく作成されたオブジェクトはスタックにプッシュされます。
スタックには、新しく作成されたオブジェクトの参照のみが積まれます。
ActionInitArray の後に続く SetVariable か SetMember アクションにより、新しく作成されたオブジェクトを変数に代入することができます。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionInitArray   | ACTIONRECORDHEADER    | ActionCode = 0x42         | 5+  |


ActionInitArray は要素数 (elems) をスタックからポップした後、 [arg1, arg2, …, argn] をポップします。

1. 引数 (または要素) の数をスタックからポップする
2. 引数がある場合、 ActionInitArray は、指定された要素数の配列オブジェクトを初期化する
3. ScriptObject として配列を初期化する
4. オブジェクトの型を Array にセットする
5. スタックから値をポップし、それを配列の初期値として代入する


### ActionInitObject

ActionInitObject は ActionInitArray と同じようにオブジェクトを初期化します。
新しく作成されたオブジェクトはスタックにプッシュされます。
スタックには、新しく作成されたオブジェクトの参照のみが積まれます。
ActionInitArray の後に続く SetVariable か SetMember アクションにより、新しく作成されたオブジェクトを変数に代入することができます。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionInitObject  | ACTIONRECORDHEADER    | ActionCode = 0x43         | 5+  |

ActionInitObject は要素数 (elems) をスタックからポップした後、 [value1, name1, …, valueN, nameN] をポップします。

1. 初期プロパティの数をスタックからポップする
2. ScriptObject としてオブジェクトを初期化する
3. オブジェクトの型を Object にセットする
4. 初期プロパティをそれぞれスタックからポップする
    - 各初期プロパティは、最初に値がポップされ、次に名前がポップされます。
    - 名前は文字列に変換されますが、値はどのような型でもかまいません。

### ActionNewMethod

ActionNewMethod は、新しいオブジェクトを作成するためにコンストラクタ関数を呼び出します。
新しいオブジェクトが作成され、コンストラクタ関数に this キーワードが渡されます。
コンストラクタ関数に引数を指定することもできます。
コンストラクタ関数の戻り値は破棄されます。
ActionCallMethod や ActionNewObject と同じように、新しく作成されたオブジェクトはスタックにプッシュされます。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionNewMethod   | ACTIONRECORDHEADER    | ActionCode = 0x53         | 5+  |

1. メソッドの名前をスタックからポップする
2. ScriptObject をスタックからポップする
    - メソッドの名前が空の場合、 ScriptObject は関数オブジェクトとして扱われ、これをコンストラクタ関数として呼び出します。
    - メソッドの名前が空でない場合、 ScriptObject 内の、そのメソッドを呼び出します。
3. 引数の数をスタックからポップする
4. メソッド呼び出しを実行する
5. 新しく作成されたオブジェクトをスタックにプッシュする
    - 特定の戻り値が無い場合 (関数が return 文を持たない場合)、コンパイラは push undefined を生成し、それをスタックにプッシュします。
    - この戻り値の undefined は、スタックからポップされる必要があります。

### ActionNewObject

ActionNewObject は、コンストラクタ関数を呼び出します。
新しいオブジェクトが作成され、コンストラクタ関数に this キーワードが渡されます。
オプションで、コンストラクタ関数の引数をスタック上に指定することもできます。
コンストラクタ関数の戻り値は破棄されます。
ActionCallMethod や ActionNewMethod と同じように、新しく作成されたオブジェクトはスタックにプッシュされます。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionNewObject   | ACTIONRECORDHEADER    | ActionCode = 0x40         | 5+  |

1. オブジェクト名 (文字列) this をスタックからポップする
2. numArgs (int) をスタックからポップする
3. 引数をスタックからポップする
4. 名前付きオブジェクトのコンストラクタ関数を呼び出す
    - コンストラクタ関数には指定された引数が渡され、新しく作成されたオブジェクトには this キーワードが使われる
5. コンストラクタ関数の戻り値は破棄される
6. 新しく作成されたオブジェクトがスタックにプッシュされる

### ActionSetMember

ActionSetMember はオブジェクトのプロパティをセットします。
プロパティが存在していなかった場合は、新しく作成されます。
存在するプロパティが指定された時は上書きされます。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionSetMember   | ACTIONRECORDHEADER    | ActionCode = 0x4F         | 5+  |

1. 新しい値をスタックからポップする
2. オブジェクト名をスタックからポップする
3. オブジェクトをスタックからポップする

### ActionTargetPath
ActionTargetPath は、指定されたオブジェクトのターゲットパスをスタックにプッシュします。
スタック上のオブジェクトの型が MovieClip の場合、オブジェクトのターゲットパスはドット区切りの表記でスタックにプッシュされます。
オブジェクトの型が MovieClip でない場合、結果はムービークリップのターゲットパスの替わりに undefined になります。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionTargetPath  | ACTIONRECORDHEADER    | ActionCode = 0x45         | 5+  |

1. オブジェクトをスタックからポップする
2. ターゲットパスをスタックにプッシュする

### ActionWith

スクリプトの with ブロックを定義します。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionWith        | ACTIONRECORDHEADER    | ActionCode = 0x94         | 5+  |
| Size              | UI16                  | 続くコードのバイト数      | 5+  |

1. with ブロックを開始するオブジェクトをスタックからポップする
2. ActionWith タグの Size (コードの長さ) をパースする
3. 呼び出しの深さが最大の深さを超えていないかチェックする
    - SWF 6+: 最大の深さは 16
    - SWF 5: 最大の深さは 8
    - with の深さが最大の深さを上回っている場合、 Size バイトのデータは実行する代わりにスキップされる
4. ActionWith タグの後ろの Size バイトのアクションコードを with ブロックの本体とする
5. with ブロックをスコープチェーンに追加する

## TypeActions

### ActionToNumber

スタックの一番上にあるオブジェクトを数値に変換し、スタックに戻します。
Object 型のものは、 ActionScript の valueOf() メソッドを呼び出すことで Number 型に変換されます。
String 型から Number 型のような、プリミティブ型同士の変換は組み込みのものを使用します。


| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionToNumber    | ACTIONRECORDHEADER    | ActionCode = 0x4A         | 5+  |

1. オブジェクトをスタックからポップする
2. 数値をスタックにプッシュする

### ActionToString

スタックの一番上にあるオブジェクトを文字列に変換し、スタックに戻します。
Object 型のものは、 ActionScript の toString() メソッドを呼び出すことで String 型に変換されます。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionToString    | ACTIONRECORDHEADER    | ActionCode = 0x4B         | 5+  |

1. オブジェクトをスタックからポップする
2. 文字列をスタックにプッシュする

### ActionTypeOf


オブジェクトの型をスタックにプッシュします。
これは、 ActionScript の TypeOf() メソッドと同等です。
返される型は次のいずれかになります。

"number", "boolean", "string", "object", "movieclip", "null", "undefined", "function"

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionTypeOf      | ACTIONRECORDHEADER    | ActionCode = 0x44         | 5+  |

1. 型を調べたいオブジェクトをスタックからポップする
2. オブジェクトの型を文字列でスタックにプッシュする


## Math actions

### ActionAdd2

ActionAdd2 は ActionAdd と似ていますが、データ型によって実行結果が異なります。
加算オペレータアルゴリズムは、 ECMA-262 Section 11.6.1 のものが使われます。
ActionAdd2 が文字列の連結に使われた場合、 arg1 に arg2 を連結させます。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionAdd2        | ACTIONRECORDHEADER    | ActionCode = 0x47         | 5+  |


1. arg1 をスタックからポップする
2. arg2 をスタックからポップする
3.  結果をスタックにプッシュする

### ActionLess2

ActionLess2 は、arg2 が arg1 より小さいか比較し、Boolean 型の戻り値をスタックにプッシュします。
このアクションは ActionLess に似ていますが、
引数のデータ型によって比較の仕方が異なります。
ECMA-262 Section 11.8.5 の比較アルゴリズムが使われます。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionAdd2        | ACTIONRECORDHEADER    | ActionCode = 0x48         | 5+  |

1. arg1 をスタックからポップする
2. arg2 をスタックからポップする
3. arg2 < arg1 で比較する
4. 戻り値を Boolean 型でスタックにプッシュする

### ActionModulo

ActionModulo は x modulo y (剰余) を計算します。
y が 0 の時は NaN 値 (0x7FC00000) をスタックにプッシュします。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionAdd2        | ACTIONRECORDHEADER    | ActionCode = 0x3F         | 5+  |

1. x, y の順番でスタックからポップする
2. x % y の値をスタックにプッシュする


## Stack operator actions

スタック操作 †

### ActionBitAnd
ActionBitAnd は 2 つの数値をスタックからポップし、ビットごとの AND を計算して、結果を S32 型の数値としてスタックにプッシュします。
引数は、 AND を実行する前に 32 ビットの符号なし整数に変換されます。
結果は 符号付き 32 ビット整数になります。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionBitAnd      | ACTIONRECORDHEADER    | ActionCode = 0x60         | 5+  |

1. arg1 と arg2 をスタックからポップする
2. 結果をスタックにプッシュする


### ActionBitLShift

ActionBitLShift はシフト回数 arg 、 値 value の順にスタックからポップし、
value は 32 ビットの符号付き整数に変換、arg の下位 5 ビットのみがシフト回数として使用されます。
arg は左シフトの回数を指します。
ActionBitLShift は結果の値を S32 型の数値としてスタックにプッシュします。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionBitLShift   | ACTIONRECORDHEADER    | ActionCode = 0x63         | 5+  |

1. arg, value の順にスタックからポップする
2. 結果をスタックにプッシュする

### ActionBitOr

ActionBitOr は 2 つの数値をスタックからポップし、ビットごとの OR を計算して、結果を S32 型の数値としてスタックにプッシュします。
引数は、 OR を実行する前に 32 ビットの符号なし整数に変換されます。
結果は 符号付き 32 ビット整数になります。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionBitOr       | ACTIONRECORDHEADER    | ActionCode = 0x61         | 5+  |

1. arg1 と arg2 をスタックからポップする
2. 結果をスタックにプッシュする

### ActionBitRShift

ActionBitRShift はシフト回数 arg 、 値 value の順にスタックからポップし、
value は 32 ビットの符号付き整数に変換、arg の下位 5 ビットのみがシフト回数として使用されます。
arg は右シフトの回数を指します。
ActionBitRShift は結果の値を S32 型の数値としてスタックにプッシュします。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionBitRShift   | ACTIONRECORDHEADER    | ActionCode = 0x64         | 5+  |

1. シフト回数をスタックからポップする
2. 値をスタックからポップする
3. 結果をスタックにプッシュする

### ActionBitURShift

ActionBitURShift はシフト回数 arg と、値 value をスタックからポップします。
値は 32 ビット符号付き整数に変換され、シフト回数は下位 5 ビットのみが使われます。
arg は右シフトの回数を指します。
ActionBitURShift は結果を UI32 型の値としてスタックにプッシュします。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionBitURShift  | ACTIONRECORDHEADER    | ActionCode = 0x65         | 5+  |

1. シフト回数をスタックからポップする
2. 値をスタックからポップする
3. 結果をスタックにプッシュする

### ActionBitXor

ActionBitXor は 2 つの値をスタックからポップし、ビットごとの XOR を実行した後、結果を S32 型の数値としてスタックにプッシュします。
引数は XOR の実行前に 32 ビットの符号なし整数に変換されます。
結果は 符号付き 整数として扱われます。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionBitXor      | ACTIONRECORDHEADER    | ActionCode = 0x62         | 5+  |

1. arg1 、 arg2 をスタックからポップする
2. 結果をスタックにプッシュする


### ActionDecrement

ActionDecrement はスタックから値をポップし、それを数値型に変換した後、
1 デクリメントした結果をスタックにプッシュします。

| Filed             | Type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionDecrement   | ACTIONRECORDHEADER    | ActionCode = 0x51         | 5+  |

- 数値をスタックからポップする
- 結果をスタックにプッシュする

### ActionIncrement

ActionIncrement はスタックから値をポップし、それを数値型に変換した後、
1 インクリメントした結果をスタックにプッシュします。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionIncrement   | ACTIONRECORDHEADER    | ActionCode = 0x50         | 5+  |

1. 数値をスタックからポップする
2. 結果をスタックにプッシュする

### ActionPush

SWF 5 で ActionPush の機能が拡張され、
8 つの新しいデータ型が追加されました。
詳しくは [ActionPush](./SWFActionModel4#actionpush) をご覧ください。


### ActionPushDuplicate
ActionPushDuplicate は、スタックの最上段にあるものを複製してスタックにプッシュします。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionPushDuplicate | ACTIONRECORDHEADER    | ActionCode = 0x4C       | 5+  |

### ActionReturn

ActionReturn は戻り値としてスタック上にプッシュされた値を返します。
戻り値が不正な値の場合は破棄されます。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionReturn      | ACTIONRECORDHEADER    | ActionCode = 0x3E         | 5+  |

1. 値をスタックからポップする

### ActionStackSwap

ActionStackSwap は、スタック最上段にある 2 つの ScriptAtoms を入れ替えます。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionStackSwap   | ACTIONRECORDHEADER    | ActionCode = 0x4D         | 5+  |

1. Item1, Item2 の順でスタックからポップする
2. Item2, Item1 の順でスタックにプッシュする

### ActionStoreRegister

ActionStoreRegister はスタックの次のオブジェクトを読み込み (ポップしない) 、 4 つのうち 1 つのレジスタに保存します。
ActionDefineFunction2 が使われている場合、 256 個のレジスタが使用可能になります。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionStoreRegister | ACTIONRECORDHEADER    | ActionCode = 0x87       | 5+  |
| RegisterNumber    | UI8                   | レジスタ番号              | 5+  |

ActionStoreRegister は、タグ内の RegisterNumber フィールドによりレジスタ番号を決定します。

(TODO: レジスタ番号は 0から始まる? Base Zero?)


