# UNSPEC

unspecified.

公式の仕様からは読み取れないが、Flash Player の実装にあたっては必要と思われる項目にこのマークが付けられています。

# UNKNOWN

公式の仕様からは読み取れない項目にこのマークが付けられています。

# CONFIRM

実際の動作で確認がとれていない項目にこのマークが付けられています。

# Character ID

Adobe の仕様書における Character ID は定義があやふやです。  
Definition tag にも Character ID という表記があり、
Dictionary にコピーされコンテンツにも Character ID という表記があります。

つまり、Character ID とだけ言われても、それが Definition tag における ID なのか Dictionary における ID なのかは、文脈を見ない事には断定できないのです。

また、説明にも2つのパターンが存在します。

- パターンA (コンテンツにおいてもユニーク)
    - [Dictionary](./SWFFileStructure#dictionary) の図のように、「Define*** tag においてもユニーク」と説明してみたり、

- パターンB (Dictionary 内でユニーク)
    - [Character ID](./SWFDisplayList#character-id) のように、「Dictionary にコピーされる際に、番号が付け直される」と説明があったりします。
    - [Using the display list](./SWFDisplayList#using-the-display-list) にも同様に「Dictionary にコンテンツを追加する際にユニークなIDを付与する」とあります。

さて本当はどちらなのでしょう?

# TagCode? TagType? TagValue?

TagCode や TagValue は TagType と同じものです。




