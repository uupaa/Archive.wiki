# SWF 3 Action Model

## SWF 3 Action

SWF 3 のActionModel は 11個

| 対象              | Action Name               | SWF |
|-------------------|---------------------------|-----|
| Frame             | [ActionPlay][]            | 3+  |
|                   | [ActionStop][]            | 3+  |
|                   | [ActionNextFrame][]       | 3+  |
|                   | [ActionPreviousFrame][]   | 3+  |
|                   | [ActionGotoFrame][]       | 3+  |
|                   | [ActionGoToLabel][]       | 3+  |
|                   | [ActionWaitForFrame][]    | 3+  |
| Open              | [ActionGetURL][]          | 3+  |
| Sound             | [ActionStopSounds][]      | 3+  |
| Utility           | [ActionToggleQuality][]   | 3+  |
|                   | [ActionSetTarget][]       | 3+  |

- ActionPlay 現在のフレームの再生を開始
- ActionStop 現在のフレームの再生を停止
- ActionNextFrame 次のフレームに移動
- ActionPreviousFrame 前のフレームに移動
- ActionGotoFrame 指定されたフレームに移動
- ActionGoToLabel 指定されたラベルの付いたフレームに移動
- ActionWaitForFrame 指定されたフレームで停止
- ActionGetURL 指定された URL の取得
- ActionStopSounds 再生中のサウンドを全て停止
- ActionToggleQuality 表示品質を High と Low で切り替え
- ActionSetTarget 次のアクションのコンテキストを名前の付いたオブジェクトに切り替え


## DoAction

- DoAction は ActionList(Queue) に Action を追加する(SWF3+)
    - ActionList に蓄積された Action は ShowFrame タグが現れた(現在のフレームを表示する)タイミングで一気に実行する(SWF3+)
    - 仕様補足 Actions の長さは明示されていないが、Actions に 0 が現れたら終端とみなす
- FileAttributes タグの ActionScript3 フィールドに 1 がセットされている時、 DoAction タグの内容は無視する(SWF9+)

| Field         | Type              | SWF |              |
|---------------|-------------------|-----|--------------|
| Header        | RECORDHEADER      | 3+  | TagType = 12 |
| Actions       | ACTIONRECORD[n]   | 3+  | 実行するアクションのリスト(ActionRecord)<br />n=0は許可 |
| ActionEndFlag | UI8 = 0           | 3+  | 常に0        |

`a = 123; b = a + 15;` な式は、以下の Action に分解され、ActionList に詰まれる(SWF4+)。
なお、数値を含む全てのデータはスタックに文字列の形で詰まれる点に注意(SWF4+)。

```
// in SWF4 ActionModel

DoAction
  [1] ActionPush(Type:0) a      // "a"    を push (stack0 = "a")
  [2] ActionPush(Type:0) 123    // "123"  を push (stack1 = "123")
  [3] ActionSetVariable         // 上から2つ pop し、最初のスタックの値と一致する名前をglobalから検索し、その変数に2つ目の値を代入
                                //           ( find(global, "a") && global["a"] = "123"; )
  [4] ActionPush(Type:0) b      // "b"    を push (stack0 = "b")
  [5] ActionPush(Type:0) a      // "a"    を push (stack1 = "a")
  [6] ActionGetVariable         // 上から1つ pop し、最初のスタックの値と一致する名前をglobalから検索し、その値を取り出し、２つ目のstackの値にpush
                                //           stack1 = "123";)
  [7] ActionPush(Type:0) 15     // "15"   を stack2 に push する
  [8] ActionAdd                 // stack2, stack1 を pop し stack1 + stack2 の結果(123+15=138)を stack 1 に push
  [9] ActionSetVariable         // stack0, stack1 を pop し global["b"] = "138" を評価
End

        +---------+ +---------+            +---------+ +---------+ +---------+ +---------+ +---------+
stack3  |         | |         |            |         | |         | |         | |         | |         |
        +---------+ +---------+            +---------+ +---------+ +---------+ +---------+ +---------+
stack2  |         | |         |            |         | |         | |         | |  "15"   | |         |
        +---------+ +---------+            +---------+ +---------+ +---------+ +---------+ +---------+
stack1  |         | |  "123"  |            |         | |  "a"    | |  "123"  | |  "123"  | |  "138"  |
        +---------+ +---------+            +---------+ +---------+ +---------+ +---------+ +---------+
stack0  |  "a"    | |  "a"    |            |  "b"    | |  "b"    | |  "b"    | |  "b"    | |  "b"    |
        +---------+ +---------+            +---------+ +---------+ +---------+ +---------+ +---------+
           [1]          [2]        [3]        [4]         [5]         [6]         [7]         [8]         [9]

                                 a = 123;                                                               b = 138;
```

## ACTIONRECORDHEADER

| Field         | Type          | bits    | SWF |              |
|---------------|---------------|---------|-----|--------------|
| ActionCode    | UI8           | 8       | 3+  | ActionCode   |
| Length        | UI16          | 16 or 0 | 3+  |              |

- ActionCode が 0x80 未満なら Length は存在しない
    - 0x80以上なら Length には ActionCode と Length フィールドを含まない ACTIONRECORDHEADER のバイト数が設定されている

## ACTIONRECORD

- ACTIONRECORD は ACTIONRECORDHEADER + ActionData の塊
- ActionDataが存在する場合は ActionCode の上位ビットは 1 にセットされる




## ActionGetURL

- ActionGetURL は UrlString で指定された URL からデータを取得する
- URL Scheme は様々指定可能。HTML URL, Image URL, SWF URL, etc...
- URL から取得したデータは TargetString で指定されるフレームに表示(提示?)される(??)
- "_level0" と "_level1" は特別なターゲット名で、他の SWF ファイルを level 0 と 1 にロードするために使用する

| Field         | Type          | SWF |              |
|---------------|---------------|-----|--------------|
| ActionGetURL  | ACTIONRECORDHEADER | 3+  | ActionCode = 0x83 |
| UrlString     | STRING        | 3+  | ターゲット URL 文字列 |
| TargetString  | STRING        | 3+  | ターゲット文字列 |

## ActionGotoFrame, ActionNextFrame, ActionPreviousFrame, ActionPlay, ActionStop, ActionWaitForFrame, ActionGoToLabel

- ActionGotoFrame は再生フレームを移動する
- ActionNextFrame は、次のフレームに進める
- ActionPreviousFrame は、前のフレームに戻る
- ActionPlay は、現在のフレームから再生を開始する
- ActionStop は、現在のフレームで再生を停止する
- ActionWaitForFrame は、指定されたフレームで停止する
    - それ以外(恐らくフレームがロードされていない)なら、指定された数のアクションをスキップする(TODO:確認)
- ActionGoToLabel は、フレームラベルで指定されたフレームに移動する
    - フレームにラベルを関連付けるには FrameLabel タグを使う

| Field             | Type               | SWF |              |
|-------------------|--------------------|-----|--------------|
| ActionGotoFrame   | ACTIONRECORDHEADER | 3+  | ActionCode = 0x81 (Length = 2) |
| Frame             | UI16               | 3+  | FrameIndex   |

| Field             | Type               | SWF |              |
|-------------------|--------------------|-----|--------------|
| ActionNextFrame   | ACTIONRECORDHEADER | 3+  | ActionCode = 0x04 |

| Field             | Type               | SWF |              |
|-------------------|--------------------|-----|--------------|
| ActionPrevFrame   | ACTIONRECORDHEADER | 3+  | ActionCode = 0x05 |

| Field             | Type               | SWF |              |
|-------------------|--------------------|-----|--------------|
| ActionPlay        | ACTIONRECORDHEADER | 3+  | ActionCode = 0x06 |

| Field             | Type               | SWF |              |
|-------------------|--------------------|-----|--------------|
| ActionStop        | ACTIONRECORDHEADER | 3+  | ActionCode = 0x07 |

| Field             | Type               | SWF |              |
|-------------------|--------------------|-----|--------------|
| ActionWaitForFrame | ACTIONRECORDHEADER | 3+  | ActionCode = 0x8A (length = 3) |
| Frame             | UI16              | 3+  | 停止する FrameIndex |
| SkipCount         | UI8               | フレームが未ロード時にスキップするアクションの数 |

| Field             | Type               | SWF |              |
|-------------------|--------------------|-----|--------------|
| ActionGoToLabel   | ACTIONRECORDHEADER | 3 +  | ActionCode = 0x8C |
| Label             | STRING            | 3+ | フレームラベル






## ActionToggleQuality

- ActionToggleQuality は、High と Low で描画品質を切り替える

| Field         | Type          | SWF |              |
|---------------|---------------|-----|--------------|
| ActionToggleQualty | ACTIONRECORDHEADER | 3+  | ActionCode = 0x08 |

## ActionStopSounds

- ActionStopSounds は、再生中の全ての音声を停止する

| Field         | Type          | SWF |              |
|---------------|---------------|-----|--------------|
| ActionStopSounds | ACTIONRECORDHEADER | 3+  | ActionCode = 0x09 |


## ActionSetTarget

- ActionSetTarget は後に続くアクションのコンテキストを切り替える
- 現在のファイルの名前付きオブジェクト (TargetName) に適用する
- 例えば、 SetTarget アクションはスプライトオブジェクトのタイムラインを調整する時に使うことが可能
- 次のアクションの順序で "spinner" という名前のスプライトをタイムラインの最初のフレームに送信する

    ```
    1. SetTarget "spinner"
    2. GotoFrame zero
    3. SetTarget " " (空文字列)
    4.  アクション終了 (Action code = 0)
    ```

    - SetTarget "spinner" で spinner オブジェクトを SetTarget "" まで適用する
    - これはアクションのコンテキストを元に戻すという意味になる
    - ターゲット名は DefineSprite と同様

| Field         | Type          | SWF |              |
|---------------|---------------|-----|--------------|
| ActionSetTarget | ACTIONRECORDHEADER | 3+  | ActionCode = 0x8B |
| TargetName    | STRING        | 3++  | アクションターゲットのターゲット |

## ActionGoToLabel

- ActionGoToLabel は、ラベルで指定されたフレームに移動する命令です。
    - FrameLabel タグを使うことでフレームにラベルを関連付けることができます。


| Field         | Type          | SWF |              |
|---------------|---------------|-----|--------------|
| ActionGoToLabel | ACTIONRECORDHEADER | 3+  | ActionCode = 0x8C |
| Label         | STRING        | 3++  | フレームラベル |





