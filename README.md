# chartableimage_creator

[chartableimage_creator.pl](src/chartableimage_creator.pl) で文字表のPNG画像を作成します。
1マスは64×64ピクセルで、黒い背景に白い文字を描きます。

## 動作環境

- Visual Studioに付属する `nmake.exe`
- Windows用のActivePerl
- 使用するActivePerlに対応した `Image::Magick` モジュール（PerlMagick）

## 使い方

リポジトリ直下で `nmake` を実行すると、同梱の文字表とフォントを使って `output/mplus-1m-regular.png` を作成します。

- **文字を変える**　[input/chartable.txt](input/chartable.txt) をUTF-8で編集します。各行の文字を半角スペースかタブで区切り、列数をそろえます。空けたいマスには全角スペースを入れます。
- **フォントを変える**　`input` にTrueTypeフォントを置き、[input/font.mk](input/font.mk) の `FONT` に拡張子を除いたファイル名を指定します。例えば `sample.ttf` なら `FONT = sample` です。

変更後にもう一度 `nmake` を実行してください。出力先は `output/フォント名.png` です。

## 作者

Tatt（[X](https://twitter.com/tatt61880) · [GitHub](https://github.com/tatt61880)）
v0.01（2013年5月2日）
