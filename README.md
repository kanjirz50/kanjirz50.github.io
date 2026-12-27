# kanjirz50.github.io

高橋寛治（Kanji Takahashi）のプロフィールページです。  
Jekyll を使わず、純粋な静的 HTML と最小限のインライン CSS（JavaScript なし・Web フォントなし）で構成しています。

## 構成

- `.nojekyll` — GitHub Pages の Jekyll ビルドを無効化
- `index.html` — プロフィール本体（インライン CSS・ライト/ダークモード自動対応）
- `404.html` — 404 ページ
- `favicon.svg` — ライト/ダーク対応 SVG ファビコン

## 外部発表の追記方法

`index.html` 内の `#talks` セクションにあるコメントアウトされた `<ol class="entry-list">` を有効化し、`<li>` を追加します。

```html
<li class="entry">
  <time class="entry-date" datetime="2026-01">2026.01</time>
  <div class="entry-body">
    <a class="entry-title" href="https://example.com" rel="noopener noreferrer">発表タイトル<span class="ext" aria-hidden="true">↗</span></a>
    <p class="entry-meta">学会・カンファレンス名</p>
  </div>
</li>
```

## ローカルプレビュー

```bash
python3 -m http.server 8000
```
