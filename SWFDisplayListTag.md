## PlaceObject

PlaceObject tagは、キャラクタを表示リストに追加します。

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | [RECORDHEADER][]  | 1+  | TagType = 4 |
| CharacterId               | UI16              | 1+  | 配置する Character ID |
| Depth                     | UI16              | 1+  | Character の深度 |
| Matrix                    | [MATRIX][]        | 1+  | 変形行列データ   |
| ColorTransform            | [CXFORM][]        | 1+  | 色変換データ     |


- CharacterId によって追加するキャラクタを特定します。
- Depth フィールドはキャラクタのスタック順を指定します。
- Matrix フィールドはキャラクタの位置・拡大縮小・回転を指定します。
- PlaceObject タグのサイズが Matrix フィールドの最後の場所を超える場合は、レコードに ColorTransform フィールドが付加されていると仮定します。
- ColorTransform フィールドは、色の効果を指定します (透明度のような)。これはキャラクタに適用されます。

表示リストには 1 回以上、同じキャラクタを異なる深度と変形行列を使って追加できます。

注: PlaceObject は SWF 3 以降のバージョンでは滅多に使われることはありません。このタグは PlaceObject2 と PlaceObject3 に置き換えられました。


## PlaceObject2

PlaceObject2 tag は、PlaceObject tag の機能を拡張したものです。

PlaceObject2 tag はキャラクタを表示リストに追加すること、既に表示リストに存在するキャラクタの属性を変更することの両方が可能です。
PlaceObject2 tag は SWF 4 ～ 5 にかけてわずかに変更されました。SWF 5 では、クリップアクション が使用可能になります。

PlaceObject2 tag は SWF 3 以降のバージョンで使用できます。

| field                     | type                  | bits      | SWF |             |
|---------------------------|-----------------------|-----------|-----|-------------|
| Header                    | [RECORDHEADER][]      | ...       | 3+  | TagType = 26 |
| PlaceFlagHasClipActions   | UB[1]                 |    1      | 3+  | SWF 5 以降: クリップアクション有り = 1 (スプライトキャラクタのみ)<br />他の場合: 常に 0 |
| PlaceFlagHasClipDepth     | UB[1]                 |    1      | 3+  | クリップ depth 有り |
| PlaceFlagHasName          | UB[1]                 |    1      | 3+  | name 有り   |
| PlaceFlagHasRatio         | UB[1]                 |    1      | 3+  | ratio 有り  |
| PlaceFlagHasColorTransform| UB[1]                 |    1      | 3+  | 色変換有り  |
| PlaceFlagHasMatrix        | UB[1]                 |    1      | 3+  | matrix 有り |
| PlaceFlagHasCharacter     | UB[1]                 |    1      | 3+  | キャラクタの配置 |
| PlaceFlagMove             | UB[1]                 |    1      | 3+  | キャラクタの移動の定義 |
| Depth                     | UI16                  |   16      | 3+  | キャラクタの深度 |
| CharacterId               | UI16                  |  16 or 0  | 3+  | 配置するキャラクタの ID |
| Matrix                    | [MATRIX][]            | ... or 0  | 3+  | 変形行列データ |
| ColorTransform            | [CXFORMWITHALPHA][]   | ... or 0  | 3+ | 色変換データ |
| Ratio                     | UI16                  |  16 or 0  | 3+  |                  |
| Name                      | STRING                | ... or 0  | 3+  | キャラクタの名前 |
| ClipDepth                 | UI16                  |  16 or 0  | 3+  | Clip depth (クリッピングレイヤー参照) |
| ClipActions               | [CLIPACTIONS][]       | ... or 0  | 3+  | SWF5 以降: クリップアクションデータ |


このタグはフラグのグループから始まり、どのフィールドを使用するかを示します。
CharacterId, Matrix, ColorTransform, Ratio, ClipDepth, Name, ClipActions がオプションで使用可能です。
Depth フィールドだけは常に必要となります。

depth は キャラクタのスタック順を決定します。
低い depth のキャラクタは、高い depth のキャラクタの下に表示されます。
depth が 1 のキャラクタは、スタックの一番下に表示されます。
1 つのキャラクタには、 1 つだけの depth が与えられます。
これは、表示リスト中のキャラクタが depth により一意に定まることを意味します (CharacterId を必要としません)。

PlaceFlagMove と PlaceFlagHasCharacter タグは、キャラクタを新しく表示リストに追加するか、既に表示リストに存在するキャラクタを変更するか、どちらか 1 つを指します。

フラグの意味は次の通りです。

- PlaceFlagMove = 0 かつ PlaceFlagHasCharacter = 1
    - 新しいキャラクタ (CharacterId を持った) が、表示リストの指定した depth に配置されます。他のフィールドは新しいキャラクタの属性をセットします。
- PlaceFlagMove = 1 かつ PlaceFlagHasCharacter = 0
    - 指定した depth のキャラクタを変更します。他のフィールドの内容で、このキャラクタの属性を変更します。depth がキャラクタごとに 1 つずつ別の値を割り当てられるので、キャラクタの特定に CharacterId フィールドを必要としません。
- PlaceFlagMove = 1 かつ PlaceFlagHasCharacter = 1
    - 指定した depth のキャラクタを取り除き、新しいキャラクタ (CharacterId を持った)を指定した depth に配置します。他のフィールドは、新しいキャラクタの属性に使用されます。
      例えば、一続きのフレームにまたがって移動するキャラクタの、最初のフレームで PlaceFlagHasCharacter がセットされていて、 PlaceFlagMove がそれ以降のフレームでセットされるとします。最初のフレームでは指定した depth と変形行列でキャラクタを作成します。続くフレームでは指定した depth にあるキャラクタの変形行列を入れ替えます。

PlaceObject2 のオプションのフィールドは次のような意味になります。

- CharacterId フィールドは表示リストに追加するキャラクタを指定します。
- CharacterId は、新しいキャラクタを追加しようとする時にのみ使われます。
- 既に表示リストに存在するキャラクタを変形しようとするときは CharacterId フィールドを使いません。
- Matrix フィールドは位置・拡大縮小・回転を指定します。新しくキャラクタを作成する時、変更する時の両方で使います。
- ColorTransform フィールドは色の変化を適用します。新しくキャラクタを作成する時、変更する時の両方で使います。
- Ratio フィールドはモーフィングの比率を指定します。新しくキャラクタを作成する時、変更する時の両方で使います。このフィールドは、キャラクタが DefineMorphShape を使って定義されている時にのみ適用され、モーフィングの適用度を調整します。Ratio が 0 の時はモーフィング開始時の状態、Ratio が 65535 の時はモーフィングが終わった時の状態でキャラクタを表示します。値は 0 ～ 65535 の間で指定でき、中間の状態は Flash Player が補完して表示します。
- ClipDepth フィールドはキャラクタの追加時に使用され、マスクしたい depth の一番上の値を指定します。ClipDepth が 0 の時はキャラクタのクリッピングを行いません。
- Name フィールドはキャラクタの名前を指定します。新しくキャラクタを作成する時、変更する時の両方で使います。このフィールドは通常、スプライトと共に使用され、SetTarget アクションでスプライトを特定する時に使います。これは、スプライト内部でアクションが実行できるようにします。
- ClipActions フィールドは、スプライトキャラクタを配置する時にのみ有効になります。これは、イベントハンドラを定義するために使用します。




### CLIPACTIONS

クリップアクションはスプライトキャラクタでのみ有効になります。
クリップアクションはスプライトキャラクタのイベントハンドラを定義します。

| field                     | type                  | bits      | SWF |             |
|---------------------------|-----------------------|-----------|-----|-------------|
| Reserved                  | UI16                  | 16        | 3+  | 常に 0      |
| AllEventFlags             | [CLIPEVENTFLAGS][]    | ...       | 3+  | クリップアクションで使用される全てのイベント |
| ClipActionRecords         | [CLIPACTIONRECORD][]  | ...       | 3+  | 個々のイベントハンドラ |
| ClipActionEndFlag         | UI16 or UI32 or none  | 16 or 32 or 0   | 3+  |             |

### CLIPACTIONRECORD

| field                     | type                  | bits      | SWF |             |
|---------------------------|-----------------------|-----------|-----|-------------|
| EventFlags                | [CLIPEVENTFLAGS][]    | ...       | 3+  | このハンドラで適用するイベント |
| ActionRecordSize          | UI32                  | 32        | 3+  | このフィールド以降で次の CLIPACTIONRECORD (または ClipActionEndFlag) までのバイトオフセット |
| KeyCode                   | UI8 or none           | 8 or 0    | 3+  | トラップするキーコード (DefineButton2 参照) |
| Actions                   | [ACTIONRECORD][]      | ...       | 3+  | 実行するアクション |


## PlaceObject3

PlaceObject3 tag は、PlaceObject2 tag の機能を拡張したものです。
PlaceObject3 では、次の機能が新しく追加されました。

PlaceObject3 tag は SWF 8 以降のバージョンで使用できます。

| field                     | type                  | bits      | SWF |             |
|---------------------------|-----------------------|-----------|-----|-------------|
| Header                    | [RECORDHEADER][]      | ...       | 8+  | TagType = 70 |
| PlaceFlagHasClipActions   | UB[1]                 | 1         | 8+  | SWF 5 以降: クリップアクション有り。それ以外の場合、常に 0 |
| PlaceFlagHasClipDepth     | UB[1]                 | 1         | 8+  | ClipDepth 有り |
| PlaceFlagHasName          | UB[1]                 | 1         | 8+  | Name 有り |
| PlaceFlagHasRatio         | UB[1]                 | 1         | 8+  | Ratio 有り |
| PlaceFlagHasColorTransform | UB[1]                | 1         | 8+  | ColorTransform 有り |
| PlaceFlagHasMatrix        | UB[1]                 | 1         | 8+  | Matrix 有り |
| PlaceFlagHasCharacter     | UB[1]                 | 1         | 8+  | キャラクタの配置 |
| PlaceFlagMove             | UB[1]                 | 1         | 8+  | キャラクタの移動を定義 |
| Reserved                  | UB[3]                 | 3         | 8+  | 常に 0 |
| PlaceFlagHasImage         | UB[1]                 | 1         | 8+  | 配置する Bitmap がクラス名かキャラクタ ID を指定する時に 1 にする。 PlaceFlagHasClassName が ClassName を使う時もしくは、 PlaceFlagHasCharacter がキャラクタ ID を使う時 |
| PlaceFlagHasClassName     | UB[1]                 | 1         | 8+  | 配置するオブジェクトがクラス名を使う |
| PlaceFlagHasCacheAsBitmap | UB[1]                 | 1         | 8+  | BitmapCache を使う |
| PlaceFlagHasBlendMode     | UB[1]                 | 1         | 8+  | ブレンドモード使用 |
| PlaceFlagHasFilterList    | UB[1]                 | 1         | 8+  | フィルタリスト使用 |
| Depth                     | UI16                  | 16        | 8+  | キャラクタの深さ |
| ClassName                 | String or none        | ...       | 8+  | 配置するクラスの名前 |
| CharacterId               | UI16 or none          | 16        | 8+  | 配置するキャラクタの ID |
| Matrix                    | [MATRIX][] or none    | ...       | 8+  | 変形行列データ |
| ColorTransform            | [CXFORMWITHALPHA][] or none  | ...       | 8+  | 色変換データ |
| Ratio                     | UI16 or none          | 16        | 8+  | |
| Name                      | STRING                | ...       | 8+  | キャラクタの名前 |
| ClipDepth                 | UI16                  | 16        | 8+  | ClipDepth (クリッピングレイヤ参照) |
| SurfaceFilterList         | [FILTERLIST][]        | ...       | 8+  | オブジェクトに適用するフィルタのリスト |
| [BlendMode](#blendmode)   | UI8                   | 8         | 8+  |  |
| BitmapCache               | UI8                   | 8         | 8+  | 0 = ビットマップキャッシュ無効, 0以外 = ビットマップキャッシュ有効 |
| ClipActions               | [CLIPACTIONS][]       | ...       | 8+  | SWF 5 以降: クリップアクションのデータ |

- PlaceFlagHasClassName フィールドは、クラス名を指定するかどうかを設定します。これは、配置するオブジェクトの型を示します。
    - ActionScript 3.0 では他の SWF 内のクラスを使ってタイムラインオブジェクトを配置する必要が出てきましたので、 ImportAssets は使用されなくなりました。
    - インスタンス化された SWF 内のオブジェクトは 16 bit のキャラクタ ID を持っていません。
    - この機能は Flash Player 9.0.45.0 以降でサポートされます。
- PlaceFlagHasImage フィールドは、表示リスト上の Bitmap オブジェクトの作成の仕方を設定します。
    - PlaceFlagHasClassName と PlaceFlagHasImage の両方が定義されている時、別の SWF ファイルから Bitmap クラスがロードされることを指し示します。すぐ次に続くフラグは、ロードされた SWF の中の BitmapData クラスの名前を指します。ここで指定された BitmapData クラスを内部データとして持つ Bitmap オブジェクトが配置されます。
    - PlaceFlagHasCharacter と PlaceFlagHasImage の両方が定義されている時は、 Bitmap が現在の SWF 内にあることを表します。 Bitmap の内部データとして使用される BitmapData は、次に続くキャラクタ ID で定義されます。これは、 BitmapData がクラスに結合されている場合にのみ起こります。クラスに結合されていない場合は、必要があれば DefineShape により、 Bitmap を塗りつぶします。
    - この機能は Flash Player 9.0.45.0 以降でサポートされます。
- PlaceFlagHasCacheAsBitmap フィールドでは、Flash Player の内部で表示オブジェクトをキャッシュするかどうかを設定します。
    - キャッシュすることで、オブジェクトの内容が変更されない時はレンダリングの速度が向上します。

- 表示オブジェクトに適用できるフィルタには次のようなものがあります。フィルタの追加と共に、表示オブジェクトはビットマップキャッシュされます。
    - Bevel, Drop shadow, Blur, Glow, Color matrix, Gradient bevel, Convolution, Gradient glow

### BlendMode

| BlendMode         |           |
|-------------------|-----------|
| 0                 | normal    |
| 1                 | normal    |
| 2                 | layer     |
| 3                 | multiply  |
| 4                 | screen    |
| 5                 | lighten   |
| 6                 | darken    |
| 7                 | difference |
| 8                 | add       |
| 9                 | subtract  |
| 10                | invert    |
| 11                | alpha     |
| 12                | erase     |
| 13                | overlay   |
| 14                | hardlight |
| 15 - 255          | 予約済み  |

### FILTERLIST

| field                     | type                  | bits      | SWF |             |
|---------------------------|-----------------------|-----------|-----|-------------|
| NumberOfFilters           | UI8                   |  8        | 8+  | フィルタの数 |
| Filter                    | FILTER[NumberOfFilters] | ...     | 8+  | フィルタのリスト |

### FILTER

| field                     | type                  | bits      | SWF |             |
|---------------------------|-----------------------|-----------|-----|-------------|
| [FilterID](#filterid)     | UI8                   | 8         | 8+  |             |
| DropShadowFilter          | If FilterID = 0, DROPSHADOWFILTER     | ... | 8+ | ドロップシャドウフィルター |
| BlurFilter                | If FilterID = 1, BLURFILTER           | ... | 8+ | ブラーフィルター |
| GlowFilter                | If FilterID = 2, GLOWFILTER           | ... | 8+ | グローフィルター |
| BevelFilter               | If FilterID = 3, BEVELFILTER          | ... | 8+ | ベベルフィルター |
| GradientGlowFilter        | If FilterID = 4, GRADIENTGLOWFILTER   | ... | 8+ | グラデーショングローフィルター |
| ConvolutionFilter         | If FilterID = 5, CONVOLUTIONFILTER    | ... | 8+ | 畳み込みフィルター |
| ColorMatrixFilter         | If FilterID = 6, COLORMATRIXFILTER    | ... | 8+ | カラーマトリックスフィルター |
| GradientBevelFilter       | If FilterID = 7, GRADIENTBEVELFILTER  | ... | 8+ | グラデーションベベルフィルター |

### FilterID

| FilterID      |                       |
|---------------|-----------------------|
| 0             | DropShadowFilter      |
| 1             | BlurFilter            |
| 2             | GlowFilter            |
| 3             | BevelFilter           |
| 4             | GradientGlowFilter    |
| 5             | ConvolutionFilter     |
| 6             | ColorMatrixFilter     |
| 7             | GradientBevelFilter   |

フィルタについては省略


## ClipEventFlags

CLIPEVENTFLAGS シーケンスは、スプライトに適用するイベントハンドラのタイプを指定します。
SWF 5 以前は、 CLIPEVENTFLAGS は 2 バイトで構成され、 SWF 6 以降では 4 バイトで構成されます。

| field                     | type                  | bits      | SWF |             |
|---------------------------|-----------------------|-----------|-----|-------------|
| ClipEventKeyUp            | UB[1]                 |   1       | 3+  | Key up イベント |
| ClipEventKeyDown          | UB[1]                 |   1       | 3+  | Key down イベント |
| ClipEventMouseUp          | UB[1]                 |   1       | 3+  | Mouse up イベント |
| ClipEventMouseDown        | UB[1]                 |   1       | 3+  | Mouse down イベント |
| ClipEventMouseMove        | UB[1]                 |   1       | 3+  | Mouse move イベント |
| ClipEventUnload           | UB[1]                 |   1       | 3+  | Clip unload イベント |
| ClipEventEnterFrame       | UB[1]                 |   1       | 3+  | Frame イベント |
| ClipEventLoad             | UB[1]                 |   1       | 3+  | Clip load イベント |
| ClipEventDragOver         | UB[1]                 |   1       | 3+  | SWF 6 以降: mouse drag over イベント 他の場合: 常に 0 |
| ClipEventRollOut          | UB[1]                 |   1       | 3+  | SWF 6 以降: mouse rollout イベント 他の場合: 常に 0 |
| ClipEventRollOver         | UB[1]                 |   1       | 3+  | SWF 6 以降: mouse rollover イベント 他の場合: 常に 0 |
| ClipEventReleaseOutside   | UB[1]                 |   1       | 3+  | SWF 6 以降: mouse release outside イベント 他の場合: 常に 0 |
| ClipEventRelease          | UB[1]                 |   1       | 3+  | SWF 6 以降: mouse release inside イベント 他の場合: 常に 0 |
| ClipEventPress            | UB[1]                 |   1       | 3+  | SWF 6 以降: mouse press イベント 他の場合: 常に 0 |
| ClipEventInitialize       | UB[1]                 |   1       | 3+  | SWF 6 以降: initialize イベント 他の場合: 常に 0 |
| ClipEventData             | UB[1]                 |   1       | 3+  | Data received イベント |
| Reserved                  | If SWF version >= 6, UB[5] | 5    | 6+  | 常に 0 |
| ClipEventConstruct        | If SWF version >= 6, UB[1] | 1    | 6+  | SWF 7 以降: construct イベント 他の場合: 常に 0 |
| ClipEventKeyPress         | If SWF version >= 6, UB[1] | 1    | 6+  | Key press イベント |
| ClipEventDragOut          | If SWF version >= 6, UB[1] | 1    | 6+  | Mouse drag out イベント |
| Reserved                  | If SWF version >= 6, UB[8] | 8    | 6+  | 常に 0 |

SWF 6 で追加されたイベントは、Flash オーサリングツールの ボタンムービークリップ 用のものです。これはスプライトの組で構成され、ボタンと同じようにスクリプトを書くことができます (BUTTONCONDACTION 参照)。
ClipEventDragOver から ClipEventPress までのイベントはボタンの状態遷移イベントです。これらはボタンイベントの説明のところに詳細が書かれています。

KeyDown と KeyUp イベントでは押されたキーを識別しません。これらのイベントのハンドラは、キーボードのキーのいずれかが押された時に実行されます (特殊なキーの場合もあります)。ハンドラの中でどのキーが押されたか特定する場合には、ActionScript の Key オブジェクトのメソッドを呼び出します。

KeyPress イベントでは、KeyDown ・ KeyUp イベントと違って、押されたキーもしくは ASCII 文字を特定します (CLIPACTIONRECORD、BUTTONCONDACTION 参照)。

## RemoveObject

RemoveObject タグは、指定されたキャラクタ ID と深度が一致するキャラクタを表示リストから削除します。

| field                     | type                  | bits      | SWF |             |
|---------------------------|-----------------------|-----------|-----|-------------|
| Header                    | [RECORDHEADER][]      | ...       | 1+  | TagType = 5 |
| CharacterId               | UI16                  | 16        | 1+  | 削除するキャラクタの ID |
| Depth                     | UI16                  | 16        | 1+  | キャラクタの深度 |

## RemoveObject2

RemoveObject2 タグは、指定された深度にあるキャラクタを表示リストから削除します。

| field                     | type                  | bits      | SWF |             |
|---------------------------|-----------------------|-----------|-----|-------------|
| Header                    | [RECORDHEADER][]      | ...       | 3+  | TagType = 28 |
| Depth                     | UI16                  | 16        | 3+  | キャラクタの深度 |

## ShowFrame

ShowFrame タグは、表示リストにあるコンテンツを表示することを Flash Player に指示します。
ファイルの読み込みはそのフレーム中で一時停止されます。
(TODO: 意味を確認)

| field                     | type                  | bits      | SWF |             |
|---------------------------|-----------------------|-----------|-----|-------------|
| Header                    | [RECORDHEADER][]      | ...       | 1+  | TagType = 1 |


