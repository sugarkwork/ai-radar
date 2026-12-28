---
name: "Pixel Buddy"
genre: "coding-agent"
url: "https://github.com/Changan-Su/pixel-buddy"
flags: ["unverified"]
risk_notes: "機能と手順はREADMEの記述に基づく。個別環境での実用性・再現性は未確認（unverified）。"
repo: "Changan-Su/pixel-buddy"
stars: 0
forks: 0
open_issues: 0
size_kb: 1335
language: "JavaScript"
created: "2026-12-26"
updated: "2026-12-26"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2137382780832972921"]
fetched_at: "2026-12-28T10:59:14.935199+00:00"
---

# Pixel Buddy

## 出来ること

- キャラクター画像または短い説明をAgentに渡し、入力欄・カード・ページの端に置くループ式のピクセルキャラクターを作る。READMEによると、プレビュー用HTML、透明GIF、静止PNG、Webサイトに組み込むJavaScriptファイル2つを出力する。

## 目的・背景

- 自分のWebページ、アプリ、ブログなどに小さなマスコットを加える用途を示している。READMEでは、コードで各フレームを描画し、ループや色の検査と、複数フレームを並べた画像を使った修正を行うとしている。

## 依存関係

- READMEでは、描画に画像生成モデルやAPIキーを使わず、JavaScriptファイルは他のライブラリに依存しないとしている。

## 実行条件

- ファイルの読み書きとコマンド実行ができるAgentが必要。スクリプトはNode.js 18以上を要し、画像を見られるモデルが望ましいとREADMEにある。適用先として、Forsionデスクトップ版、Claude Code、Codexを挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 他のAgentでは `npx skills add Changan-Su/pixel-buddy` で導入し、キャラクター画像を添付するか説明を入力して、作りたい動きや配置を依頼する。READMEでは、Agentが配置する辺・見た目・動き・表示タイミングを確認し、プレビューを生成すると説明している。

## 変更履歴

- 2026-12-28: 初回登録
