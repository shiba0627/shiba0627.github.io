# ブログの仕組み

**1記事 = 1フォルダ** です。記事の本文 (`index.html`) と、その記事で使う画像などはすべて同じフォルダに入れます。

```
blog/
├── README.md            ← このファイル
├── style.css            ← 全記事共通のデザイン（通常は触らない）
├── blog.js              ← 全記事共通のスクリプト（通常は触らない）
├── _template/
│   └── index.html       ← 新しい記事のひな形
├── null2n/              ← 記事「null2n」のフォルダ
│   ├── index.html       ←   本文
│   ├── 1.jpg            ←   この記事の画像
│   └── 2.jpg
├── marugen-ramen/
│   ├── index.html
│   └── 1.jpg
├── ...
└── null2n.html など     ← 旧URL用の転送ファイル（編集不要・新しく作る必要もなし）
```

公開URLはフォルダ名がそのまま使われます: `https://shiba0627.github.io/blog/null2n/`

## 新しい記事の追加手順

例として id を `lab-trip` にする場合:

1. `blog/_template/` フォルダをコピーして `blog/lab-trip/` にする
2. `blog/lab-trip/index.html` の ★ の部分を書き換える
3. 画像を `blog/lab-trip/` に置き、本文から**ファイル名だけ**で読み込む
   ```html
   <img src="1.jpg" alt="写真の説明">
   ```
   PDF なども同様に `<a href="slides.pdf">` で OK。
4. `blog.html` の記事一覧の一番上に1件追加する
   ```html
   <a class="entry" href="blog/lab-trip/index.html" data-cat="life">
   ```
5. 直前の記事の `index.html` の pager に「次の記事」リンクを足す
   ```html
   <a class="next" href="../lab-trip/index.html">...</a>
   ```
6. `sitemap.xml` に `https://shiba0627.github.io/blog/lab-trip/` を追加
7. （任意）トップページ `index.html` の Blog 欄に載せる場合は `href="blog/lab-trip/index.html"`

## パスの書き方まとめ（記事の index.html から見て）

| 読み込むもの             | 書き方                         |
| ------------------------ | ------------------------------ |
| この記事の画像・ファイル | `1.jpg`                        |
| 他の記事                 | `../<id>/index.html`           |
| ブログ一覧               | `../../blog.html`              |
| トップページ             | `../../index.html`             |
| 共通 CSS / JS            | `../style.css` / `../blog.js`  |
