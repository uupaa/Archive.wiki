# Actions

SWF における Action とは、マウスの移動やクリックといったインタラクションをどのように扱うかを決定する仕組みを指す。
Action をどのように扱うかは ActionModel で定義されている。

ActionModel は SWF のバージョン毎に拡張(継ぎ足し),転用,統廃合が行われており、SWF 3 の ActionModel から順番に理解していく必要がある。

## ActionModel

SWF3 は計算ができない(スクリプトが実行できない) ActionModel だったが、SWF4 でスタック式に大改造が行われ、計算が可能になった。
SWF3 の動作を継承しつつ SWF4 ではパラメタの受け渡し方法が変化しているため注意が必要。

SWF4 で導入された Add, Device, Multiply, Subtract は数値型を文字列として処理し、Boolean を 0 or 1 としてスタックに積むなど、未成熟なものだった。
文字列の連結が(数値と同様に) +演算子ではなく add という文字列連結用の特別な命令が必要なのも、元を辿ればスタックの設計が未熟な事から起因していた。

- SWF3 のActionModel
    - アクションは DoAction チャンクのActions フィールドで定義する(SWF3+)
    - DoAction でアクションリストを定義する(SWF3+)
        - SWF3までは引数が必要なアクションはフィールドにその値を設定する(SWF3まで)
    - アクションリストは現在のフレームを表示する(ShowFrameタグが現れた)タイミングで一気に実行する(SWF3+)
        - アクションスクリプトに記述した他のリソースを参照するコードは、ShowFrameが現れるまで評価されない(遅延ロード/遅延評価に対応するため)(SWF3+)
            - アクションスクリプト内からMovieClipを参照する際にShowFraemまでに参照を解決できれば良く、DoActionタグが登場した時点ではそれらは存在しなくても問題がない
        - アクションから他のアクションを呼び出せる(SWF3+)
        - アクションを開始したらアクションリストが空になるまで実行する(SWF3+)
    - ActionStop, ActionPlay, ActionGoToFrame は this に対して適用される(SWF3+)
        - ActionSetTarget は Flash ユーザインターフェイスの中の Tell ターゲット (Tell Target) を呼び、常にアクションコマンドは他のファイルか DefineSprite に送られる(???)(SWF3+)

- SWF4 のActionModel
    - SWF3までは引数が必要なアクションはフィールドにその値を設定するが、SWF4で廃止されスタック式になった(SWF3,SWF4+)
        - アクションリストの実体は LIFO のスタック(SWF4+)
        - ActionPush を使いパラメータをスタックにプッシュし演算を行う(SWF4+)
        - パラメータをスタックにpushし、結果をスタックからpopる(SWF4+)
    - 式や値の評価、条件分岐、ループが利用できる(SWF4+)
    - SWF 3 のアクションと異なり、SWF 4 ではタグ埋め込み式のパラメータを使用しない(SWF3, SWF4)
    - プログラムカウンタ(SWF4+)
        - 実行ポイントをPC(プログラムカウンタ)と呼ぶ
        - PC の値は、現在実行中の Action の次の Action のアドレスになる
        - ActionJump を使う事で PC の値を入れ替える事でフロー制御を行う(つまり、フロー制御は LongJump = GOTO で実現している)
        - ActionJump(goto)に指定する飛び先は、現在のPCとの相対値となる。＋方向と−方向にジャンプが可能

- SWF5 のActionModel
    - SWF4 のActionModel に JavaScript 風のオブジェクトモデルと、データタイプ、関数を追加




