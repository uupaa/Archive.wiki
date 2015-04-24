# SWF File Structure

| part                  | max length         | SWF |                    |
|-----------------------|--------------------|-----|--------------------|
| [Header](#header)     | 1                  | 1+  | 必須                |
| [FileAttributes][]    | 1                  | 8+  | 任意(SWF8+では必須) |
| Tag                   | [UNKNOWN][]        | 1+  | 任意               |
| End tag               | 1                  | 1+  | 必須               |

SWF file は Header から始まり、それに幾つかの Tag が続く構造になっています

- Header はSWFファイルを示すシグネチャ,バージョン,ファイルサイズなどの情報を持っています
- Tag はデータの種類を表すヘッダとデータの塊でできています(チャンクと言い換える事もできます)
    - Flash Player が理解できない Tag は読み飛ばされます
    - SWF file は End tag で終了します。
    - Tag は Definition tag と Control tags の2種類に分類されます
        - Definition tag は Character と呼ばれるオブジェクトを定義し、[Dictionary](#dictionary) に集約しています
        - Control tag は Character の処理とファイルのフロー制御に使用されます

## Header

| field             | type      | bits  | SWF |                 |
|-------------------|-----------|-------|-----|-----------------|
| Signature         | UI8 x 3   | 8 x 3 | 1+  | "FWS" or "CWS"  |
| Version           | UI8       | 8     | 1+  | SWF File Version |
| FileLength        | UI32      | 32    | 1+  | SWF File のファイルサイズ |
| FrameSize         | [RECT][]  | ?     | 1+  | フレームサイズ  |
| FrameRate         | UI16      | 16    | 1+  | フレームレート(8.8)  |
| FrameCount        | UI16      | 16    | 1+  | 総フレーム数    |

- SWF File は 3byte のシグネチャから始まります
    - Signature が "FWS" なら非圧縮SWF(SWF3+)
    - Signature が "CWS" なら圧縮SWF(SWF6+)
        - CWS なら 8byte以降(FrameSize以降)が zlib で圧縮されています
- Version が 0x06 なら Flash 6 (SWF file format version 6)を意味します
- FileLength は SWF File 全体のファイルサイズです
    - ls xxx.swf の結果とFileLengthの値は一致します
    - [UNSPEC][] SWFのパースを行う際に FileLength のチェックを行ってください
        - FileLength が実際の値と異なっていた場合でも無視して再生を続ける Flash Player の実装も多くありますが、できれば警告をだすべきでしょう(MAY)
- FrameRate には LittleEndian の 8bit + 8bit フォーマットでフレームレートが格納されています
    - FrameRate が 0x00, 0x0a なら 10.00 frames/sec で再生してほしいという意味になります
    - FrameRate は期待値であり、ローエンドデバイスで期待通りに動作するとは限りません
- FrameCount は総フレーム数です。この数だけ ShowFrame タグが存在します


# Tag ordering in SWF files

以下のルールを守るかぎり、Tag は任意の順番で配置することが可能です。

[UNSPEC][]: 以下のルールを守らない場合は実行を中止するのが望ましいでしょう(SHOULD)

- SWF8 以降では FileAttributes tag を一番最初に配置する必要があります(MAY)
- 他の Tag から前方参照されるタグは、参照元の Tag よりも前に配置しすべきです (SHOULD)
- 依存関係の無い Tag は最後に配置します (SHOULD)
- Definition tag は Control tag によって参照される前に配置する必要があります (MUST)
<!--
- Streaming sound tag は、再生する順序通りに配置する必要があります (MUST)
    - 再生順序と異なる場合は、配置した順に再生されます
 -->
- End tag を SWF file の最後に配置する必要があります (MUST)
    - [UNSPEC][]: End tag が無い場合はそこをファイルの終端とみなし動作しても良いですが、適切な警告を出すべきでしょう(MAY)

# Definition and Control tags

Tag は Definition tag と Control tags の2種類に分類されます。

- Definition tags
    - Flash Player は Dictionary と呼ばれる key/value pair を格納するリポジトリに key([DicID][]) と value(Character) を記録します
        - Definition tag が持つ Character ID を [DefID][] と呼びます
        - Dictionary にコピーされたオブジェクトが持つ、割り当てられたユニークな Character ID を [DicID][] と呼びます。
        - Character は シェイプ・テキスト・ビットマップ・サウンド等のコンテンツデータです
- Control tags
    - Dictionary に存在する Character のインスタンスの作成と処理、ファイルのフロー制御を行います


## Dictionary

Dictionary は、[DicID][] と Character を格納する key/value 型のオンメモリストレージです。

```js
// dictionary の擬似コード
var dictionary = new WeakMap();
var key = 1;                // character id (DicID)
var value = new ShapeTag(); // character

dictionary.set(key, value);
```

Dictionary は以下のフローで構築を行います。

1. Definition tag によってシェイプ・ビットマップ・サウンド等のコンテンツが定義されます
2. Definition tag のそれぞれのコンテンツに Character ID (DefID) が割り当てられます
3. Dictionary にコンテンツが Character ID 毎にコピーされます
4. Control tag が Character ID を使って、Dictionary からコンテンツを取得し操作を行います


- Definition tag はそれぞれユニークな ID によって識別されます
    - ID の複製はできません
    - ID = 0 は予約済みです (NULL Character)
    - ID = 1, 2, 3 といった感じに順番に割り当てが行われます
- Dictionary は Control tag と Definition tag の両方から参照される
    - 複雑なキャラクタを定義するために Definition tag は Dictionary を参照することがあります

次の図は Definition tag, Control tag 及び Dictionary の関係を示しています

![](http://gyazo.com/b95d5535c2a1e20622b9e7ef884c31e1.png)

## Processing a SWF file

SWF ファイルの読み込みは以下の流れで行います。

- Flash Player は先頭からファイルを読み進め [ShowFrame][] タグが出現するまでタグを処理します
- ShowFrame タグが登場したら DisplayList を画面に反映させ、次のフレームを処理するまでアイドル状態になります
- ShowFrame タグを処理する前に存在した Control Tag の内容は Queue(DisplayList) に貯め置かれた状態になります
    - 描画が終わったら Queue は空になり、以降のフレームではこの動作を繰り返し行います


## File compression strategy

SWF ファイルは工夫を凝らすことで出来るだけコンパクトなサイズを維持するようになっています。

- Reuse
    - SWF file 中の Dictionary に登録された項目を再利用しています
        - 例: シェイプ・ボタン・サウンド・フォント・ビットマップなど
        - Dictionary に登録された Character は様々な所から参照され再利用されます
            - [CONFIRM][]: remove MovieClip しても参照は消えない? 安全にリソースを解放できるタイミングは保証されているのか??
- Compression
    - シェイプは効率的なデルタ符号化により圧縮されています
    - 最後の座標を次の図形のスタート地点として利用し、絶対座標ではなく相対座標で表現しています
- Default values
    - Matrix (行列) や Color transform (色変換) の構造体のように余り使用されないフィールドは省略可能にしています
- Change Encoding
    - SWF file は差分のみを保持しています
    - これは Display List の中における Shape Data 構造体の place-move-remove で見ることができます
- Shape data Structure
    - Shape data 構造体は、サイズを小さくしたり、
      アンチエイリアスを適用した画像を効率よくレンダリングするためにユニークな構造を採用しています



[UNSPEC]: ./SWFNote#unspec
[UNKNOWN]: ./SWFNote#unknown
[CONFIRM]: ./SWFNote#confirm

[FileAttributes]: ./SWFTagFormat#fileattributes
[RECT]: ./SWFBasicDataTypes#rect


