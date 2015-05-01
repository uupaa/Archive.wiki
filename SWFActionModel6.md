# SWF 6 Action Model

SWF 6 では、 DoInitAction アクション定義タグと、いくつかの新しいアクションバイトコードが追加されました。

## SWF 6 Action

| Action Type       | Action Name               | SWF |
|-------------------|---------------------------|-----|
|                   | DoInitAction              | 6+  |
|                   | ActionInstanceOf          | 6+  |
|                   | ActionEnumerate2          | 6+  |
|                   | ActionStrictEquals        | 6+  |
|                   | ActionGreater             | 6+  |
|                   | ActionStringGreater       | 6+  |


## DoInitAction

DoInitAction は、 DoAction タグと似ています。
これは、実行するための一連のバイトコードを定義します。
DoInitAction によって定義されたアクションは、DoAction により定義されたアクションの実行前に、 1 度だけ実行されます。

たまに、 ActionScript によって最初のスプライトが作られる前に、アクションが実行されないといけない場合があります。
よくあるのは、 ActionScript のスプライトクラスに関連した Object.registerClass の呼び出しです。
この呼び出しは一般的に、 ActionScript の #initclip プラグマの中に見つけることができます。
DoInitAction は、この #initclip プラグマの実装に使われます。

DoInitAction タグは、アクションを適用したいスプライトを 1 つ指定します。
1 つのフレームにいくつもの DoInitAction を含めることができます。
これらのアクションは、タグの出現した順に実行されます。
しかし、 SWF ファイル中では、 DoInitAction タグは各スプライトに 1 つだけしか含めることができません。

DoInitAction タグに含まれるアクションは、フレーム中の普通のアクションの実行前に、タグの出現時点で即時実行されます。
この動作は、 1 回目のフレーム出現時にのみ適用されます。
再生位置の調整により、後で同じフレームが出現した時には、 DoInitAction の内容はスキップされます。

SWF 9 以降で、 FileAttributes タグの ActionScript3 フィールドが 1 にセットされている場合、 DoInitAction タグに含まれる内容は無視されます。

> (注) DoAction タグの開始直後にアクションを設定しても、 DoInitAction タグと同じ効果は得られません。
> Flash Player は、DoAction タグの最初のアクションの前に、タグに関連するスプライトオブジェクトを作成します。
> DoInitAction に含まれるアクションは、それらの実行前に発生します。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 6+  | TagType = 59 |
| Sprite ID                 | UI16              | 6+  | アクションを適用するスプライト |
| Actions                   | ACTIONRECORD[0 以上] | 6+ | 実行するアクションのリスト |
| ActionEndFlag             | UI8               | 6+  | 常に 0 |

### ActionInstanceOf

ActionInstanceOf は、 ActionScript の instanceof() 演算子を実装します。
これは Boolean 値を返す演算子で、左オペランド (通常、オブジェクト) が、右オペランドに渡したコンストラクタ関数で表されるクラスのインスタンスであるかどうかを示します。

SWF 7 以降では、 ActionInstanceOf はインターフェイスもサポートします。
右オペランドのコンストラクタに、インターフェイスオブジェクトの参照を渡し、かつ左オペランドがそのインターフェイスを実装している場合、 ActionInstanceOf は、左オペランドが右オペランドのインスタンスであるかどうか、正確に報告します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionInstanceOf  | ACTIONRECORDHEADER    | ActionCode = 0x54         | 6+  |

1. スタックから、 constr 、 obj を順番にポップする
2. obj が、 constr のインスタンスかどうか判定する
3. 戻り値 (ブール値) をスタックにプッシュする

### ActionEnumerate2

ActionEnumerate2 は ActionEnumerate と似ていますが、引数を String 型のオブジェクト名で渡す代わりに、スタック上にオブジェクトの型を入れて渡します。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionEnumerate2  | ACTIONRECORDHEADER    | ActionCode = 0x55         | 6+  |

1. obj をスタックからポップする
2. スタックに null 値をプッシュする。これは、スロット名の配列の最後を示す
3. obj の、各スロット名を String 型でスタックにプッシュする

> (注) スロット名の配列の順番は未定義

### ActionStrictEquals

ActionStrictEquals は ActionEquals2 と似ていますが、
引数の型を考慮した等価判定を行います。
ActionScript で、 === (厳密等価演算子)を実装するのに使われます。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionStrictEquals | ACTIONRECORDHEADER   | ActionCode = 0x66         | 6+  |

1. arg1 と arg2 をスタックからポップする
2. スタックに Boolean 型の戻り値を 1 つプッシュする

### ActionGreater

ActionGreater は、 ActionLess2 と逆のことを行います。
以前は、引数をプッシュする順番を入れ替えて ActionLess, ActionNot と実行することでエミュレートしていたので ActionGreater はありませんでした。
しかし、この引数入れ替えによる処理はいくつかのケースで驚いたことが起こっていました。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionGreater     | ACTIONRECORDHEADER    | ActionCode = 0x67         | 6+  |

1. arg1 と arg2 をスタックからポップする
2. arg2 > arg1 で比較する
3. スタックに Boolean 型の戻り値を 1 つプッシュする

### ActionStringGreater

ActionStringGreater は、 ActionStringLess と逆のことを行います。
このアクションコードは、 ActionGreater と同じ理由で追加されました。

| filed             | type                  |                           | SWF |
|-------------------|-----------------------|---------------------------|-----|
| ActionStringGreater | ACTIONRECORDHEADER    | ActionCode = 0x68       | 6+  |

1. arg1 と arg2 をスタックからポップする
2. バイトごとに arg2 > arg1 で比較する
3. スタックに Boolean 型の戻り値を 1 つプッシュする

