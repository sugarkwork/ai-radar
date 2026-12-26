---
name: "Sandcove（沙滩小筑）"
genre: "other"
url: "https://github.com/guzhezao/sandcove"
repo: "guzhezao/sandcove"
license: "GPL-3.0"
stars: 116
language: "TypeScript"
created: "2026-10-28"
updated: "2026-10-28"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 3225
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132317157229040053"]
fetched_at: "2026-12-26T19:28:30.346866+00:00"
---

# Sandcove（沙滩小筑）

## 出来ること

- READMEによると、砂地を掘る・盛る・水を注ぐ操作で水路や水池を作り、砂の塔・城壁・弧状の堤を地形として造形できます。海嘯を起こして防壁や地形の変化を観察でき、視点の回転・拡大縮小にも対応します。小人は歩行し、水を避け、波にさらわれることがあります。得点はなく、現時点でセーブとレベル機能はありません。

## 目的・背景

- READMEでは、基盤となったSandboardを拡張し、砂地ツール、水流シミュレーション、侵食、海嘯、人物、音を加えた海辺のサンドボックスと説明しています。玩法はSteamの『Sandcastle』に着想を得たと記載されています。

## 依存関係

- README記載の実装技術はTypeScript、Vite、WebGPU、WGSLです。ローカル実行ではNode.js 24を推奨し、依存関係の導入に`npm ci`を使います。

## 実行条件

- WebGPU対応ブラウザーとハードウェアアクセラレーションが必要です。デプロイ時はHTTPS、ローカルではlocalhostを利用できます。GPUテストには利用可能なWebGPU/Dawnアダプターが必要で、GPUのない通常のCI環境では実行できない場合があります。機器性能により動作の滑らかさが変わり、WebGPUが使えない場合は案内が表示されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：`git clone https://github.com/guzhezao/sandcove.git`、`cd sandcove`、`npm ci`、`npm run dev`の順に実行し、ターミナルに表示されたローカルアドレスをブラウザーで開きます。

## 変更履歴

- 2026-12-26: 初回登録
