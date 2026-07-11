# チケットエックス / ticket X DESIGN A / Image 2 完成パッケージ

スピードスター版と同一内容・同一構成で、ブランドを「チケットエックス / ticket X」に変更した姉妹サイト用パッケージです。

## Image 2生成素材

- `static/top-design-a.png` — 承認デザインと同構図のTOP完成画像
- `static/top-design-a-body.png` — 実装用TOP（ヘッダー部分を除いた版）
- `static/top-design-a-mobile.png` — Image 2生成のスマホ専用TOP
- `static/top-design-a-mobile-body.png` — 実装用スマホTOP
- `static/logo-design-a.png` — Image 2生成のDESIGN Aロゴ
- `static/items-design-a.png` — 商品券・安心セクション
- `static/diagnosis-design-a.png` — 30秒診断セクション
- `static/flow-design-a.png` — LINE査定・発送・本人確認セクション

## 組み込み

既存TOPテンプレートへ `static/design-a-image2.css` と画像4種を追加し、`<main>` の直前でCSSを読み込んでください。`index.html` は公開中のHTML・診断JS・FAQ・LINE導線を保持した動作確認用の完全版です。

`<link rel="stylesheet" href="/static/design-a-image2.css?v=20260711">`

## 維持内容

- 現行の本文、運営情報、FAQ
- LINEリンクとUTM引き継ぎ
- 30秒診断のJavaScript
- 法務ページリンク
