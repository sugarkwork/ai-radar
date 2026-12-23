---
name: "MapLibre GL JS"
genre: "other"
url: "https://github.com/maplibre/maplibre-gl-js"
repo: "maplibre/maplibre-gl-js"
license: "unknown"
stars: 12395
language: "TypeScript"
created: "2020-12-08"
updated: "2026-12-22"
forks: 1439
open_issues: 316
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1100907
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RoundtableSpace/status/2122800695682507095"]
fetched_at: "2026-12-23T06:25:43.591464+00:00"
---

# MapLibre GL JS

## 出来ること

- 公式READMEは、GPU加速によるベクタータイル描画を使って、WebサイトやWebViewベースのアプリに地図を表示できると説明しています。READMEには地図の表示、地形、画像アニメーション、ヒートマップ、3D建物などの例への案内があります。

## 目的・背景

- 投稿者は、GTA 6の隠し場所・乗り物・イースターエッグを探すためのインタラクティブなマップを自作する候補の一つとして紹介しています。これは投稿者の提案であり、MapLibre GL JS単体でそのマップやゲーム情報を提供するという意味ではありません。

## 依存関係

- READMEの導入例はHTMLからunpkg上のCSSとESモジュールを読み込みます。追加の依存関係についてREADMEの提示範囲では確認できません。

## 実行条件

- READMEの例はHTMLのheadにCSSを含め、bodyに地図コンテナとJavaScriptモジュールを置く構成です。コンテナ要素、地図スタイルURL、初期中心座標、ズーム値を指定します。対応ブラウザー等の条件は提示されたREADME本文では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- HTMLのheadに `https://unpkg.com/maplibre-gl@latest/dist/maplibre-gl.css` を読み込みます。bodyに幅400px・高さ300pxの `div id="map"` を置き、module scriptで `https://unpkg.com/maplibre-gl@latest/dist/maplibre-gl.mjs` を読み込みます。`new maplibregl.Map({container:'map', style:'https://demotiles.maplibre.org/style.json', center:[-74.5,40], zoom:9})` のように初期化します。これはREADME掲載の例で、ここでの実機動作確認を示すものではありません。

## 変更履歴

- 2026-12-23: 初回登録
