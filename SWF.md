# SWF file spec

このドキュメントは、
[SWFファイルフォーマットに関する資料](http://wwwimages.adobe.com/www.adobe.com/content/dam/Adobe/en/devnet/swf/pdf/swf-file-format-spec.pdf)に書かれていない仕様の漏れ(仕様の行間)を補完し、
Flash Player を実装する上で必要となる情報を提供する事を目的としています。

## Flash Lite and SWF versions

Flash Lite はロースペックモバイルデバイス(フィーチャーフォン, ガラケー)でも動作が可能なように、
Flash をベースに仕様をコンパクトにまとめたものです。

Flash Lite は基本的な部分を Flash から受け継いでいますが、制限が多く、扱いが異なる点も多く存在します。

以下は Flash Lite のベースとなった Flash (SWF) のバージョン対応表です。

| Flash Lite  | Base              | ActionScript |
|-------------|-------------------|--------------|
| 1.0, 1.1    | Flash 4 (SWF4)    | 1.0          |
| 2.0, 2.x    | Flash 7 (SWF7)    | 1.0          |
| 3.0         | Flash 7 (SWF7)    | [2.0][]      |
| 3.1         | Flash 8 (SWF8)    | [2.0][]      |

## 日本で発売されたフィーチャーフォンとFlash Lite の対応表

日本で発売されたフィーチャーフォンがどの Flash Lite をサポートしているかは [FPSpec](https://github.com/uupaa/FPSpec.js/blob/master/lib/FPSpec.js) から読み取る事ができます。

- docomo, au, Softbank の 2010年以降に発売された端末の多くが Flash Lite 3.0 または 3.1 をサポートしています
- Flash Lite 3.0 からは ActionScript 2.0 が使用可能です。

# Flash Lite is over

Flash CS6 を最後に Flash オーサリングツールから Flash Lite への書き出し機能が削除されました。  
2014年において Flash Lite は既に過去の規格です。


[2.0]: http://help.adobe.com/ja_JP/AS2LCR/Flash_10.0/help.html?content=00001605.html


<hr />


### ProductInfo tag

undocumented tag.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 1+  | TagType = 41 |
| ProductID                 | UI32              | 1+  | 0: Unknown, 1: MM Flex, 2: MM Flex.NET, 3: Adobe Flex |
| Edition                   | UI32              | 1+  | 0: Developper, 1: Full commercial, 2: None commercial, 3: Educational, 4: Not for resale, 5: Trial, 6: None |
| Version                   | String            | 1+  | "4.0.0.14159" |
| CompileDate               | String            | 1+  | "Wed Apr 21 03:23:16 GMT-0400 2010" |
| 
