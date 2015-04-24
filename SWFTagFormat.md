# Tag Format

- SWF のタグ(チャンク)のヘッダには2種類(short, long)のフォーマットが存在する
    - short は 62 byte までデータを積載可能。63byte以上を扱う場合は long を選択する
    - long は 2 GB までデータを積載可能
        - TODO: 2GB 以上は扱えない???

## RECORDHEADER short

| Field             | Type              | SWF |              |
|-------------------|-------------------|-----|--------------|
| TagCodeAndLength  | UI16              | 3+  | TagType + TagLength |

- TagCodeAndLength は 上位10bit で TagType を表し、下位6bit で TagLength(チャンク長)を表す
    - TagLength は RECORDHEADER 自体の長さ(UI16 = 2byte)を含まない
- TagCodeAndLength はリトルエンディアンで読み書きする


## RECORDHEADER long

| Field             | Type              | SWF |              |
|-------------------|-------------------|-----|--------------|
| TagCodeAndLength  | UI16              | 3+  | TagType + TagLength(= 0x3F) |
| Length            | SI32              | 3+  | TagLength

- TagCodeAndLength は 上位10bit で TagType を表し、下位6bit には 0x3F が格納されている
- TagCodeAndLength はリトルエンディアンで読み書きする
    - Length フィールドに長さチャンク長が格納されている
        - TODO: Length には TagCodeAndLength の長さ(UI16 = 2byte) は含まれない??
        - TODO: Length には Length 自体の長さ(SI32 = 4byte) は含まれない??



## FileAttributes

FileAttributes tag はSWF file の特徴を定義するタグです。
このタグはSWF8 未満では不要ですが、SWF8 以降では必須です(SWF8+)

| field             | type              | SWF |                     |
|-------------------|-------------------|-----|---------------------|
| Header            | RECORDHEADER      | 8+  | Tag type = 69       |
| Reserved          | UB[1]             | 8+  | 常に0               |
| UseDirectBlit     | UB[1]             | 10+ | hardware accelerated するかしないか |
| UseGPU            | UB[1]             | 10+ | GPU による合成をするかしないか |
| HasMetadata       | UB[1]             | 8+  | Metadata tag を含むか含まないか |
| ActionScript3     | UB[1]             | 9+  | ActionScript 3.0 を使うか使わないか |
| Reserved          | UB[2]             | 8+  | 常に0               |
| UseNetwork        | UB[1]             | 8+  | 1でremote fileにアクセス可能|
| Reserved          | UB[24]            | 8+  | 常に0               |

- HasMetadata が 1 なら SWF file は Metadata tag を含んでいます
- UseNetwork
    - 1 なら local で動作している SWF file で remote ファイルにアクセスできます(local にはアクセスできなくなります)
    - 0 なら local で動作している SWF file は local ファイルにアクセスできます
- UseDirectBlit は wmmode = "direct" と同じです
- UseGPU は wmmode = "gpu" と同じです

