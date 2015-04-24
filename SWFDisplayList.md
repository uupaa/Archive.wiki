# Display List

SWF file におけるフレームの表示は以下の流れで行われます

1. Definition tag で定義された Character が Character ID と共に Dictionary に保存されます
2. フレームに表示する Character が Dictionary から DisplayList にコピーされます
3. ShowFrame タグが現れたタイミングで DisplayList の内容を描画します

## depth と DisplayList

- DisplayList は階層構造(Tree)であり、子要素がさらに子要素を持つことができます
- 全ての Character は DisplayList における表示順番を決定する depth 値を持ちます。最小値は1です
- depth の値が小さいものが下に、大きいものが上に表示されます
    - [UNSPEC][] つまり DisplayList の子要素の中で最も depth が小さいものから先に描画を行います
    - [UNSPEC][] 適切なタイミングで depth 値による sort を行う必要があります
- 同じ Character が DisplayList に複数回登場するのは構いませんが、depth はユニークです。同じ depth 値をもつ Character が他に存在する事は許されません

以下の Control tag が DisplayList を制御するために使用されます

| Control tag   |                                                       | SWF |
|---------------|-------------------------------------------------------|-----|
| PlaceObject   | DisplayList に Character を追加                       | 1+  |
| PlaceObject2  | DisplayList に Character を追加。depth を変更する     | ?   |
| PlaceObject3  | DisplayList に Character を追加。depth を変更する     | ?   |
| RemoveObject  | DisplayList から Character を削除                     | 1+  |
| RemoveObject2 | 指定した depth をもつ Character を DisplayList から削除 | ? |
| ShowFrame     | DisplayList の内容を描画                              | ?   |

PlaceObject と RemoveObject は古いタグです。SWF3以降のバージョンではめったに使用されません。

## Character ID

Definition tag における Character ID と、Dictionary にコピーされた Character ID は異なります。

![](http://gyazo.com/ee74d24954ae54b9327ff6201d31d551.png)

この図の左側(Definition)では Character ID は全て 1 ですが、Dictionary にコピーする際に ID は 1, 2, 3 に変化しています。  
このどちらも Character ID という表記になっていると紛らわしい事この上ないため、
混乱を避ける意味でも今後は、Definition tag における ID を DefID と呼び、 Dictionary にコピーされた Character の ID を DicIDと呼びます。

表示処理の流れを示すと、以下のようになります。

1. まず3つのオブジェクト(Shape, Text, Sprite)を定義します
    - この時点の Character ID は全て 1 です
2. これらのオブジェクトは Dictionary にコピーされる段階で ID 1, ID 2, ID 3 を付与されます
    - Shape (ID = 1) は、depth = 1 で DisplayList の一番下に配置されています
    - Text (ID = 2) は、depth = 2 と depth = 4 の合計2回配置されています
    - Sprite (ID = 3) は、depth = 3 で配置されています



## Clipping layers

Flash Player は DisplayList の中で Clipping layer と呼ばれる特別な種類のオブジェクトをサポートしています

- Clipping layer は実際には表示されません。他のオブジェクトの一部を覆い隠すために使用します
    - PlaceObject2 の ClipDepth に、Clipping layer によってマスクしたい一番上の depth を指定します


```
例:

Shapeを depth = 1 に配置(一番底に配置)し、ClipDepth = 4 を指定すると、
depth が 2〜4 の全ての Character が、depth = 1 に配置した Shape の形でマスクされる。

4 より上に配置した Character はマスクされずに表示される
```

![](http://gyazo.com/8c207008b66c5ed0b4c0ab8ca5e62a30.png)


## Using the display list

以下の手順で、作成したアニメーションを表示します

1. Definition tag でそれぞれの Character を定義します
   - 各 Character にユニークな Character ID を付与し Dictionary に追加します

2. PlaceObject2 タグにより、DisplayListにキャラクタを追加します。
    - PlaceObject2 タグは表示するキャラクタを指定し、さらに次のような属性を付与します。
    - 深度 (depth)
        - 深度の値により、キャラクタの配置のスタック順を指定します。低い値のキャラクタは高い値のキャラクタより下に表示されます。一番下のキャラクタの深さ値は 1 です。1 つのキャラクタには 1 つの深さ値が与えられます。
    - 変形行列
        - キャラクタを配置する時の座標、拡大縮小、回転角度を指定します。
        - 1 つのキャラクタを同時に 2 つ以上 (違う深さ値で) 、別の変形行列を使って配置することができます。
    - 色変換 (オプション)
        - 配置したキャラクタに色の効果を適用します。色の効果は、透明度と色の変化を含みます。
    - Name (オプション)
        - キャラクタを一意に識別します。これは SetTarget アクションで使われます。SetTarget は、スプライトオブジェクトの中でアクションを適用する時に使います。
    - ClipDepth 値 (オプション)
        - 配置されたキャラクタによってマスクされる最大の深さを指定します。
    - Ratio (オプション)
        - 配置されたキャラクタがどのように変形して表示されるかを調整します。0 はキャラクタの変形開始時点の表示、65535 は変形終了時点の表示をします。

3. ShowFrame タグを使って、DisplayListの内容をスクリーンに表示します。

4. PlaceObject2 タグを使って、DisplayListのそれぞれのキャラクタを変形します。
    - それぞれの PlaceObject2 は、深さの与えられたキャラクタに新しい変形行列を割り当てます。
    - 深さはキャラクタに 1 つのみなのでキャラクタ ID は指定されません。

5. ShowFrame タグを使って、新しい場所にキャラクタを表示します。
    - ステップ 4, 5 を繰り返してアニメーションします。
    - 注: フレーム間でキャラクタが変化しない場合は、変化しなかったキャラクタを
      フレームの後で入れ替える必要はありません。

6. RemoveObject2 タグを使って、それぞれのキャラクタをDisplayListから削除します。
    - 削除するキャラクタの判定には深さ値のみが必要となります。



