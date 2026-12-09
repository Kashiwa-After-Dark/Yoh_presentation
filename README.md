# 研究発表会の原稿

| フォルダ | 置くもの・使い方 |
| --- | --- |
| `sections/` | 各自が担当する章・節の `.tex` を置く。|
| `figures/` | 原稿に載せるグラフ・写真・図のファイルを置く。グラフはPDF、写真はJPGやPNGなどを使う。 |
| `preview/` | 各執筆者の確認用PDFと、二人の原稿を統合したPDFを組版する。 |
| `UTF8/` | 配布されたサンプル。<br> プレビューのコンパイルはこのフォルダから実行する。 |
<br>

## 個別プレビューと統合版

| 用途 | 組版の入口 | 出力 |
| --- | --- | --- |
| [@r4U001](https://github.com/r4U001) の担当原稿を確認 | `preview/preview-n.tex` | [preview-n.pdf](preview/preview-n.pdf) |
| [@kumadesu4649](https://github.com/kumadesu4649) の担当原稿を確認 | `preview/preview-k.tex` | [preview-k.pdf](preview/preview-k.pdf) |
| 全章を統合して確認 | `preview/main.tex` | [preview.pdf](preview/preview.pdf) |

### 執筆中の確認

※ TeX環境は各自で用意。
1. それぞれ自分のブランチで `sections/` にある担当原稿を書く。
2. 各自の担当 `preview-n.tex` もしくは `preview-k.tex` の `\input` に、自分の担当原稿のパスを書く。仮の参照行を使う場合は、ファイル名を合わせて行頭の `%` を外す。
3. PDFを更新したいときは、`UTF8/` から各ファイルの冒頭にある手順で組版し、上の表にある自分用のPDFを開く。組版環境は各自で用意する。

### 統合版の作成

二人の原稿を `main` ブランチに統合したら、`preview/main.tex` に全章の `\input` を掲載順に並べる。二人の元原稿をまとめて組版し、章番号・図表番号・本文中の参照を全体でそろえる。二人で `preview.pdf` を確認する。

現時点では「整形と形式」を読み込んでいる。統合版は、原稿ファイルへの参照を有効にして再組版すると本文が表示される。
