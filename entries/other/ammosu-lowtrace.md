---
name: "Lowtrace"
genre: "other"
url: "https://github.com/ammosu/lowtrace"
repo: "ammosu/lowtrace"
license: "MIT"
stars: 1
language: "JavaScript"
created: "2026-12-20"
updated: "2026-12-20"
forks: 2
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 67212
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、ゲーム・ツール・テスト・README・開発記録は2026年12月20日にGPT-6.3 Astraが生成し、その後タッチ端末向け描画設定に変更が加えられた。README記載の測定値は変更前のもの。ゲームの実機動作や説明された操作の再現性は独立確認していない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138485298346487891"]
fetched_at: "2026-12-31T09:16:09.213726+00:00"
---

# Lowtrace

## 出来ること

- 架空の山岳地帯をウィングスーツで飛び、地形や指定ルート上の特徴物を通過して得点するブラウザーゲーム。READMEにはFlight schoolの練習、複数ルート、操作方法、着地手順が記載されている。ゲーム内の数値や操作説明はゲームについてのもので、実際のウィングスーツ飛行を教えるものではない。

## 目的・背景

- READMEによると、ゲーム、開発ツール、テスト、README、開発記録は2026年12月20日にGPT-6.3 Astraが一度のセッションで作成した。山岳、イベント、パイロット、装備、標章は架空。形状・テクスチャ・音はコードで生成されている。

## 依存関係

- 開発時はこのディレクトリで `npm run serve` を実行する手順が示されている。READMEは依存パッケージの一覧をこの抜粋内で説明していない。

## 実行条件

- 配布形態は `dist/index.html` の単一ファイル版で、WebGL 2対応ブラウザーが必要。READMEはデスクトップのChromeまたはEdgeを推奨し、キーボード、マウス、ゲームパッド、タッチ操作を案内している。言語は英語と繁體中文。

対応言語: READMEがゲーム内で明記する言語は英語と繁體中文。（出典: https://github.com/ammosu/lowtrace）
日本語対応: READMEに記載されたゲーム内言語は英語と繁體中文で、日本語対応の記載は確認できない。日本語に対応しないとの明示的な記載もないため、日本語対応は不明。（出典: https://github.com/ammosu/lowtrace）

## 最短手順

- `dist/index.html` をWebGL 2対応ブラウザーで開く。タイトル画面でFlight schoolを選ぶと8つの短い練習を開始できる。開発時は `npm run serve` を実行してローカルで開く。

## 変更履歴

- 2026-12-31: 初回登録
