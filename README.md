# 整体Lien LP GitHub Pages版

このフォルダを GitHub Pages の公開ブランチへそのまま上書きできます。

## ファイル構成

- `index.html`: LP本体
- `styles.css`: レイアウト、CTAクリック領域、FAQ/口コミUI
- `app.js`: 予約リンク設定、UTM引き継ぎ、FAQ開閉、計測タグ差し込み
- `thanks.html`: サンクスページ
- `assets/`: LPパネル画像

## 画像仕様

スマホ表示390pxを基準に、Retina向け画像を同梱しています。

- `panel-*-cv-780.webp`: DPR 2x向け
- `panel-*-cv-1242.webp`: DPR 3x向け
- `panel-*-cv-1242.png`: PNGフォールバック

`index.html`では `srcset` / `sizes` を指定しているため、端末に応じて適切なWebPが読み込まれます。

## 予約リンク

初回体験CTAは `index.html` 上部の `window.LIEN_LP_CONFIG.reservationUrl` で管理しています。

現在の遷移先:

`https://reserve.quick-reserve.com/lien?view=eyJ2ZXJzaW9uIjoyLCJzdG9yZXMiOlt7ImlkIjoyMDV9XX0%3D`

## 編集しやすいHTMLセクション

以下は画像ではなくHTMLで実装しています。

- 口コミ
- FAQ
- CTAリンク
- Googleマップリンク

口コミを非表示にする場合は、対象の `.review-card` に `data-display-review="false"` または `is-hidden` を付けてください。

## SEO / 表示速度

- canonical / OGP / Twitter Card 設定済み
- LocalBusiness系の構造化データ設定済み
- LCP画像は preload / fetchpriority 設定済み
- パネル画像は width / height 属性を入れてCLSを抑制
- CSSは画像を `width: 100%; height: auto;` で自然縮小
