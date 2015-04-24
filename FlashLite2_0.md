# Flash Lite 2.0 spec

TODO: 未着手

# Methods

- 型変換
    - int(num:Number):Integer 整数化する。Math.round と同じ効果
    - Number(var:Any):Number 数値化
    - String(var:Any):String 文字列化
- 数値/文字列操作
    - random(num:Intege):Integer 0〜num(numは含まない)までのランダムな値を取得する
    - マルチバイト対応
        - global.mbchr(ascii:Number):String ASCII/S-JISの文字コードを文字列に変換
        - global.mbord(str:String):Integer 先頭の文字を文字コードに変換
        - global.mblength(str:String):Integer 文字数を返す
        - global.mbsubstring(str:String, start:Integer, length:Integer):String 文字列の一部を取り出す

    - マルチバイト非対応
        - global.chr(ascii:Number):String ASCII コードを文字列に変換
        - global.ord(str:String):Integer 先頭の文字を文字コードに変換
        - global.length(str:String):Integer 文字数を返す
        - global.substring(str:String, start:Integer, length:Integer):String 文字列の一部を取り出す
- open
    - global.getURL(url:String):void URLを開く。URL Sheme 以外も指定可能(例: 電話を掛ける)
    - global.loadVariables(url:URLString, to:String):void 外部ファイルを to で指定した場所(階層)に読み込む
    - global.loadVariablesNum(url:URLString, level:Integer):void 外部ファイルを level で指定した階層に読み込む
- MovieClip
    - global.duplicateMovieClip(src:MovieClipNameString, dup:MovieClipNameString, depth:Integer):void ムービークリップのコピーを作成する
    - global.getProperty(target:MovieClipNameString, key:String):Any ムービークリップのプロパティの値を取得する
        - なかったら何が返る?
    - global.setProperty(target:MovieClipNameString, key:String, value:Any):void ムービークリップのプロパティの値を設定する
        - なかったら追加する?
    - global.loadMoive(swf:URLString, target:movieClipInstanceNameString):void? - swf を読み込み target に指定したMovieClipインスタンスと置き換える
    - global.loadMovieNum(swf:URLString, target:LevelInteger):void? swf を level で指定した階層に読み込む。読みこんだMovieClipインスタンスは _level からアクセス可能
    - global.removeMovieClip(target:MovieClipNameString|LevelInteger):void? target を削除
        - 存在しない場合は?
    - global.unloadMovie(target:MovieClipNameString):void? target をアンロード
        - 存在しない場合は?
    - global.unloadMovieNum(target:LevelInteger):void? target をアンロード
        - 存在しない場合は?
- Scene
    - global.prevScene():void 前のシーンに移動し再生を停止する
        - 前のシーンがなかった場合はどこに行く? 先頭? 末尾?
    - global.nextScene():void 次のシーンに移動し再生を停止する
        - 次のシーンがなかった場合はどこに行く? 先頭? 末尾?
- Frame
    - global.play():void 次のフレームに移動し再生を開始する
    - global.stop():void 再生を停止する。フレームスクリプトに記述するとそのフレームで停止できる
    - global.prevFrame():void 前のフレームに移動し再生を停止する
        - 前のフレームがなかった場合はどこに行く? 先頭? 末尾?
    - global.nextFrame():void 次のフレームに移動し再生を停止する
        - 次のフレームがなかった場合はどこに行く? 先頭? 末尾?
    - global.gotoAndPlay(target:frameNumber|frameLabelString):void 指定したフレームに移動し再生を続ける
    - global.gotoAndStop(target:frameNumber|frameLabelString):void 指定したフレームに移動し再生を停止する
    - global.ifFrameLoaded(target:frameNumber|frameLabelString):Boolean 指定したフレームが読み込まれているか確認する
- Event
    - on():? ボタンイベントハンドラを定義する
- Function
    - global.call(target:frameLabelString):Any? フレームスクリプトの中からラベルに一致する関数を実行する
    - global.eval(expr:expressionString):Any 文字列をAS2とみなし動的に実行する
        - Flash Player 6 以降では eval を使い変数の値を設定できない
    - global.tellTarget(target:MovieClipNameString) { expression... } 任意のMovieClipに対し指示を与える。フレームスクリプトに記述する
- Special
    - global.set(name:String, value:Any):void `name = value` を行う
    - global.getTimer():timeStampNumber 起動時間からのミリ秒を返す
    - global.stopAllSound():void サウンドを全て停止する
    - global.toggleHighQuality():void アンチエイリアスのON/OFFを切り替える
    - global.trace(message:Any):void トレースを出力する
    - global.fscommand(command:String):Any 端末固有のコマンドを実行する
        - Launch
    - global.fscommand2(command:String):Any 端末固有のコマンドを実行する
        - Escape
        - ExtendBacklightDuration
        - FullScreen
        - GetBattryLevel
        - GetDateDay
        - GetDateMonth
        - GetDateWeekday
        - GetDateYear
        - GetDevice
        - GetDeviceID
        - GetFreePlayerMemory
        - GetLanguage
        - GetLocaleLongDate
        - GetLocaleTime
        - GetMaxBatteryLevel
        - GetMaxSignalLevel
        - GetMaxVolumeLevel
        - GetNetworkConnectStatus
        - GetNetworkGeneration
        - GetNetworkName
        - GetNetworkRequestStatus
        - GetNetworkStatus
        - GetPlatform
        - GetPowerSource
        - GetSignalLevel
        - GetTimeHours
        - GetTimeMinutes
        - GetTimeSeconds
        - GetTimeZoneOffset
        - GetTotalPlayerMemory
        - GetVolumeLevel
        - Quit
        - ResetSoftKeys
        - SetFocusRectColor
        - SetInputTextType
        - SetQuality
        - SetSoftKeys
        - StartVibrate
        - StopVibrate
        - Unescape


# Path

Movie 内における path の指定。URLと同様の階層構造で指定できる

- / ルート
- ./ カレント
- ../ １つ上
- ./x/y x の下のy

# global properties

- _root:MovieClip ルートMovieClip
    ```js
    // ルート階層にある smallCat MovieClip の jump ラベルから再生を行う
    // AS2
    _root.smallCat.gotoAndPlay("jump");

    // AS1
    tellTarget("/smallCat") {
        gotoAndPlay("jump");
    }
    ```

- _parent:MovieClip 親MovieClip
    ```js
    // 親の階層にある bigDog MovieClip の2フレーム目を表示し止める
    // AS2
    _parent.bigDog.gotoAndStop(2);

    // AS1
    tellTarget("../bigDog") {
        gotoAndStop(2);
    }
    ```

- MovieClip rectangle
    - _x:Twips = 0 MovieClip の X座標
    - _y:Twips = 0 MovieClip の y座標
    - _height:Twips = 0 MovieClip の高さ
    - _widht:Twips = 0 MovieClip の幅

- MovieClip matrix
    - _rotation:degreeInteger = 0 MovieClip の回転角度
    - _xscale:Twips? = 1 MovieClip の横方向の倍率
    - _yscale:Twips? = 1 MovieClip の縦方向の倍率

- MovieClip alpha
    - _alpha:Integer = 100 MovieClipの透明度。0 で非表示, 100 で表示
    - _visible:Boolean = true MovieClipの表示/非表示

- Other
    - _currentframe:Integer = 0 再生ヘッドが存在するフレーム番号
    - _totalframe:Integer = 0 MovieClip の合計フレーム数

    - _focusrect:Boolean = false フォーカスを表す矩形を表示する
    - _frameloaded:Boolean = false ロード済みのフレーム数
    - _highquality:Integer = 2 MovieClip の再生品質, 2=最高品質, 1=高品質, 0=アンチエイリアスなし
    - _level:Integer = 0 loadMovieNum() で読み込まれた場合に使用する
    - _name:String = "" MovieClip のインスタンス名
    - _target:PathString = "" MovieClip のパス

- Text
    - scroll:Integer = 0 テキストのスクロールに使用する
    - maxscroll:Integer = 0 テキストのスクロールに使用する

# Syntax

```
if (...) {
} else {
}

switch (...) {
case a: ...
    break;
default:
}

for ( ; ; ) {
    break;
    continue;
}

while (...) {
    ...
}

do {
    ...
} while (...);
```

```
/* block comment */
// line comment */
a = 1;
a + b;
a += 1;
a - b;
a -= b;
a ? b : c;
a++;
a--;
++a;
--a;
a / b;
a /= b;
a % b;
a %= b;
a * b;
a *= b;
a.b.c;
!a;
a && b;
a || b;
a == b;
a <> b; (a != b は使えない?)
a > b;
a < b;
a >= b;
a <= b;
(a * (b + c))
"string"
"string" eq "..." (等しければtrue)
"string" gt "..." (より大きければtrue)
"string" ge "..." (より大きいか等しければtrue)
"string" ne "..." (等しくなければtrue)
"string" lt "..." (より小さければtrue)
"string" le "..." (より小さいか等しければrue)


a = "1" + "2";  (FlashLite 1.1 では add("1", "2"))



# CAP(端末固有スペックの判別)

- global._capCompoundSound:Integer = 0
- global._capEmail:Integer = 0
- global._capLoadData:Integer = 0 loadMovie(), loadMovieNum(), loadVariables(), loadVariablesNum() が使用可能なら1
- global._capMFi:Integer = 0
- global._capMIDI:Integer = 0
- global._capMMS:Integer = 0
- global._capMP3:Integer = 0
- global._capSMAF:Integer = 0
- global._capSMS:Integer = 0
- global._capStreamSound:Integer = 0
- global._cap4WayKeyAS:Integer = 0
- global.$version:Any = 0



