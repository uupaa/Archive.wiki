# 制御タグ

制御タグは SWF ファイル内で扱うファイル、フレーム、再生に関する調整を行います。

- SetBackgroundColor
- FrameLabel
- Protect
- End
- ExportAssets
- ImportAssets
- EnableDebugger
- EnableDebugger2
- ScriptLimits
- SetTabIndex
- FileAttributes
- ImportAssets2
- SymbolClass
- Metadata
- DefineScalingGrid
- DefineSceneAndFrameLabelData

## SetBackgroundColor

SetBackgroundColor は、画面の背景色を指定します。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | [RECORDHEADER][]  | 1+  | TagType = 9 |
| BackgroundColor           | [RGB][]           | 1+  | 画面の背景色 |


## FrameLabel

FrameLabel タグは、現在のフレームに名前を付与します。
ActionGoToLabel で、フレームを特定するためにこの名前を使用します。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 3+  | TagType = 43 |
| Name                      | STRING            | 3+  | フレーム名  |

SWF 6 以降では、FrameLabel タグの 名前付きアンカー の拡張が使用可能です。
名前付きアンカーは特別な種類のフレームラベルで、 ActionGoToLabel を使ってフレームを検索されます。検索時は HTML シンタックスが使われます。
ブラウザのプラグイン版でバージョン 6 以降の Flash Player は、ブラウザのロケーションバーの URL のアンカー指定がチェックされます (URL の最後に付いた、 #anchorname のような部分です)。ロケーションバーでアンカー指定がある場合、 Flash Player は同じ名前の付いた、名前付きアンカー付きの FrameLabel タグから再生を開始します (名前が存在する場合)。それ以外の場合は、通常、フレーム 1 から再生されます。 Flash Player が名前付きアンカーのフレームに到達した時、アンカー指定をブラウザのロケーションバーに追加します。
この機能により、ユーザがブックマークに URL を追加して、SWF ファイルの同じポイントに戻ってくることができるようになります。
名前付きアンカーを作成する時は、アンカー名の終端 null バイトの後に、null でないバイトを挿入します(Named Anchor flag)。

### NamedAnchor

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 6+  | TagType = 43 |
| Name                      | Null-terminated STRING. (0 is NULL) | 6+ | フレームのラベル |
| Named Anchor flag         | UI8               | 6+  | 常に 1 |


## Protect

Protect タグは、ファイルがオーサリング環境での編集用にインポートできないことを示します。
Protect タグにデータがない場合 (tag length = 0)、 SWF はインポート不可になります。
このタグがファイル中に含まれる場合、オーサリングツールはロード時にファイルを編集不可として扱います。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 2+  | TagType = 24 |

Protect タグがデータを含む場合 (tag length is not 0)、 SWF ファイルはパスワードが一致した時にインポート可能になります。
タグに含まれるデータは null 終端文字列で、 MD5 でハッシュ化されたパスワードを指定します。
パスワードの指定は、 SWF 5 以降で使用可能です。

## End

End タグは、ファイルの終端を示します。
これはファイルの終端に必ず配置する必要があります。
End タグは、スプライトの定義の終わりにも必要になります。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 1+  | TagType = 0 |

## ExportAssets

ExportAssets タグは、 SWF ファイルの一部が他の SWF ファイルからインポート可能であることを示します (ImportAssets 参照)。
例えば、ある SWF ファイルに埋め込まれたカスタムフォントの Font キャラクタをエクスポートして、同じ Web サイト上の 10 個の SWF ファイル間で共有するというようなことができます。
エクスポートされたそれぞれのキャラクタは、文字列で識別できます。
フォント以外のキャラクタもエクスポート可能です。

ExportAssets タグの中のキャラクタ ID に同じ値のものが 2 回以上出現した場合は、最後に定義された Name 識別子が使われます。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 5+  | TagType = 56 |
| Count                     | UI16              | 5+  | エクスポートするアセットの数                |
| Tag1                      | UI16              | 5+  | エクスポートする最初のキャラクタの ID       |
| Name1                     | STRING            | 5+  | エクスポートする最初のキャラクタの識別子    |
|   :                       |                   |     |                                             |
| TagN                      | UI16              | 5+  | エクスポートする最後のキャラクタの ID       |
| NameN                     | STRING            | 5+  | エクスポートする最後のキャラクタの識別子    |


## ImportAssets

ImportAssets タグは、キャラクタを他の SWF ファイルからインポートします。
インポートする SWF ファイルの場所は、 URL で指定します。
インポートされたアセットは、他のキャラクタと一緒にディクショナリに追加されます。

インポートする SWF ファイルの URL は、絶対パスまたは相対パスで指定します。
相対パスの場合、現在の SWF ファイルからの相対位置になります。

1 フレームの範囲内で、他のタグがインポートしたアセットに依存する場合、それよりも前に ImportAssets タグを配置する必要があります。

Flash Player 8 以降では、 ImportAssets は無視されます。
ImportAssets2 タグを代わりに使ってください。

ImportAssets は、 SWF 5 以降 ～ SWF 7 以前の範囲で使用可能です。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 5-7 | TagType = 57 |
| URL                       | STRING            | 5-7 | ソース SWF の URL |
| Count                     | UI16              | 5-7 | インポートするアセットの数 |
| Tag1                      | UI16              | 5-7 | インポートする最初のキャラクタのキャラクタ ID<br />(エクスポート側の SWF ファイルとキャラクタ ID を合わせる必要はない) |
| Name1                     | STRING            | 5-7 | インポートする最初のキャラクタの識別子<br />(エクスポート側の SWF ファイルと識別子を合わせる必要がある) |
|   :                       |                   |     |                     |
| TagN                      | UI16              | 5-7 | インポートする最後のキャラクタのキャラクタ ID |
| NameN                     | STRING            | 5-7 | インポートする最後のキャラクタの識別子 |


## EnableDebugger

EnableDebugger タグは、デバッグを有効にします。
EnableDebugger タグのパスワードは、Protect タグと同様に MD5 アルゴリズムでハッシュ化されています。

Flash Player 6 以降の場合、 EnableDebugger タグは無視されます。
これは、デバッグ情報のフォーマットが SWF 6 で変更になったためです。
SWF 6 以降の場合、 EnableDebugger2 タグを代わりに使ってください。

EnableDebugger タグは SWF 5 でのみ使用可能です。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 5   | TagType = 58 |
| Password                  | Null-terminated STRING. (0 is NULL) | 5 | MD5 ハッシュ化されたパスワード |


## EnableDebugger2

EnableDebugger2 タグは、デバッグを有効にします。
Password フィールドは、 Protect タグと同様に MD5 アルゴリズムでハッシュ化されます。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 6+  | TagType = 64 |
| Reserved	                | UI16	常に 0      | 6+  |             |
| Password	Null-terminated | STRING. (0 is NULL)   | 6+ | MD5 ハッシュ化されたパスワード |


## ScriptLimits

ScriptLimits タグには 2 つのフィールドがあり、デフォルトの最大再帰深度と ActionScript のタイムアウト時間をオーバーライドします。

MaxRecursionDepth フィールドは、 ActionScript の最大再帰制限を指定します。
デフォルトでは 256 にセットされています。これは、 0 より大きい数で変更することが可能です。

ScriptTimeoutSeconds フィールドは、 ActionScript の最大処理秒数を指定します。
これは、警告ダイアログボックスが表示されるまでの秒数で、停止するかそのまま続行するか選ぶことができます。
デフォルト値はプラットフォームによって違い、 15 ～ 20 秒の範囲で設定されています。
このデフォルト値は変更可能です。

ScriptLimits は、 SWF 7 以降で使用可能です。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 7+  | TagType = 65 |
| MaxRecursionDepth         | UI16              | 7+  | 再帰の最大の深さ |
| ScriptTimeoutSeconds      | UI16              | 7+  | 警告ダイアログボックスが表示されるまでのActionScript の最大実行時間 |


## SetTabIndex

TODO:

## FileAttributes

TODO:

## ImportAssets2

ImportAssets2 タグは、 ImportAssets を置き換えるもので、 SWF 8 以降で使用できます。
今のところ、機能的には ImportAssets2 と ImportAssets タグは同じものです。

ImportAssets2 タグは、キャラクタを他の SWF ファイルからインポートします。
インポートする SWF ファイルの場所は、 URL で指定します。
インポートされたアセットは、他のキャラクタと一緒にディクショナリに追加されます。

インポートする SWF ファイルの URL は、絶対パスまたは相対パスで指定します。
相対パスの場合、現在の SWF ファイルからの相対位置になります。

1 フレームの範囲内で、他のタグがインポートしたアセットに依存する場合、それよりも前に ImportAssets2 タグを配置する必要があります。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 8+  | TagType = 71 |
| URL                       | STRING            | 8+  | ソース SWF の URL |
| Reserved                  | UI8               | 8+  | 常に 1      |
| Reserved                  | UI8               | 8+  | 常に 0      |
| Count                     | UI16              | 8+  | インポートするアセットの数 |
| Tag1                      | UI16              | 8+  | インポートする最初のキャラクタのキャラクタ ID <br />(エクスポート側の SWF ファイルとキャラクタ ID を合わせる必要はない) |
| Name1                     | STRING            | 8+  | インポートする最初のキャラクタの識別子(エクスポート側の SWF ファイルと識別子を合わせる必要がある)
|   :
| TagN                      | UI16              | 8+  | インポートする最後のキャラクタのキャラクタ ID |
| NameN                     | STRING            | 8+  | インポートする最後のキャラクタの識別子 |


## SymbolClass

SymbolClass タグは、 SWF ファイル内のシンボルと ActionScript 3.0 クラスとの紐付けに使用されます。
これは、ExportAssets タグの ActionScript 3.0 版です。
キャラクタ ID が 0 の場合、クラスが SWF のメインタイムラインに紐付けられます。
これは、 SWF の root クラスを意味します。

SymbolClass タグ内のクラス一覧は、他の SWF ファイルで使うことができます
(StartSound2, DefineEditText (HasFontClass), PlaceObject3 (PlaceFlagHasClassName, PlaceFlagHasImage) 参照)。

例えば、ある SWF ファイルに埋め込まれたカスタムフォントの Font クラスをエクスポートして、同じ Web サイト上の 10 個の SWF ファイル間で共有するというようなことができます。


| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 9+  | TagType = 76 |
| NumSymbols                | UI16              | 9+  | このタグにより紐付けるシンボルの数 |
| Tag1                      | UI16              | 9+  | シンボルに紐付けるための 16 bit のキャラクタタグ ID |
| Name1                     | STRING            | 9+  | シンボルに紐付けるための ActionScript 3.0 クラスの fully-qualified なクラス名<br />このクラスは、 DoABC タグにより既に宣言されている必要がある |
|   :                       |                   |     |               |
| TagN                      | UI16              | 9+  | シンボル N のタグ ID |
| NameN                     | STRING            | 9+  | シンボル N の fully-qualified なクラス名 |


## Metadata

Metadata tag は外部プロセスに対し、SWF file を説明するためのオプショナルなタグです。
例えば検索エンジンなどが Metadata tag を利用することもあるでしょう。
Flash Player は常にこのタグを無視します。

Metadata tag が SWF file に含まれている場合は、
FileAttributes tag の HasMetadata flag がセットされます。
Metadata tag は複数回登場できません。

訳: データフォーマットについては省略します。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 1+  | TagType = 76 |
| Metadata                  | String            | 1+  | XML Metadata |

## DefineScalingGrid

DefineScalingGrid タグは、9 スライススケーリングの概念を導入します。
これは、スプライトもしくはボタンのキャラクタに、部品スタイルのスケーリングを適用します。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 8+  | TagType = 78 |
| CharacterId               | UI16              | 8+  | スケーリンググリッドを適用するスプライトもしくはボタンのキャラクタの ID |
| Splitter                  | RECT              | 8+  | スライスグリッドの真ん中の領域を指す矩形 |

DefineScalingGrid タグを適用する時、 Flash Player はスプライトかボタンを 9 つの部分に分かれたグリッドのような領域に分割します。
キャラクタの大きさが変更される時、 9 つの領域は、それぞれ独立してスケーリングされます。
角にあたる部分は大きさが変更されず、残りの部分は必要であれば拡大、縮小されます。

Splitter フィールドは、スケーリンググリッドの 9 つの領域のうち、真ん中の部分にあたるところの矩形を指定します。
Flash Player は真ん中の領域の矩形を使って、 9 スライスグリッドを作成します。
真ん中の矩形領域の幅と高さは、最低 1 twip (1/20 ピクセル) 以上である必要があります。
0 の場合は、Flash Player は DefineScalingGrid タグを無視します。
スプライトかボタンに DefineScalingGrid が割り当てられている時、キャラクタの 9 つの領域は次の図のようにしてスケーリングされます。

![](http://gyazo.com/82935bd532093f321a21e26551377e99.png)

9 スライススケーリングは、指定されたキャラクタの子要素にはなりません。
テキストを内側に入れたりすることもできません。
オブジェクトの形を変更するだけです。

DefineScalingGrid の付いたスプライトかボタンは、回転とゆがみの効果を付けることができません。
しかしこの制限は、9 スライスされたオブジェクトの親要素または子要素には適用されないので、親要素に対して回転・ゆがみの効果を適用することで 9 スライスされたオブジェクトにも効果を適用することができます。

Flash Player は形状にフィットさせるためにキャラクタを引き伸ばします。
9 スライスされたキャラクタが最初のサイズより小さくされた時、 5 つの可変サイズの領域が小さくなっていきます。
最小サイズに到達した時、 Flash Player はキャラクタを元の 9 スライススケーリングの無い状態のサイズに戻します。

## DefineSceneAndFrameLabelData

DefineSceneAndFrameLabelData タグは、ムービークリップ用のシーンとフレームラベルデータから成ります。
シーンはメインタイムラインのみをサポートしています。他の全てのムービークリップは 1 つのシーンとしてエクスポートされます。

(TODO: 意味がよくわからない)

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | ?   | TagType = 86 |
| SceneCount                | EncodedU32        | ?   | シーンの数 |
| Offset1                   | EncodedU32        | ?   | シーン 1 のフレームオフセット |
| Name1                     | STRING            | ?   | シーン 1 の名前 |
|   :                       |                   | ?   |  |
| OffsetN                   | EncodedU32        | ?   | シーン N のフレームオフセット |
| NameN                     | STRING            | ?   | シーン N の名前 |
| FrameLabelCount           | EncodedU32        | ?   | フレームラベルの数 |
| FrameNum1                 | EncodedU32        | ?   | フレームラベル #1 のフレーム番号(0 ベースでシンボルはグローバル化される) |
| FrameLabel1               | STRING            | ?   | フレームラベル #1 のフレームラベル文字列 |
|   :                       |                   | ?   |  |
| FrameNumN                 | EncodedU32        | ?   | フレームラベル #N のフレーム番号(0 ベースでシンボルはグローバル化される) |
| FrameLabelN               | STRING            | ?   | フレームラベル #N のフレームラベル文字列 |


