---
name: "H3 Motion Context"
genre: "video-gen"
url: "https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context"
repo: "NikoDemon80/ComfyUI-H3-Motion-Context"
license: "GPL-3.0"
stars: 1572
language: "Python"
created: "2026-08-07"
updated: "2026-12-25"
forks: 175
open_issues: 1
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 17
size_kb: 3707
archived: false
flags: ["unverified"]
risk_notes: "Nexusの一部機能（スクロール等）はNodes 2.0で動作しないとREADMEに記載されています。効果に関する記述はREADMEの説明であり、独立した実測結果ではありません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mapte_fireball/status/2136430712547147781"]
fetched_at: "2026-12-25T18:18:11.185196+00:00"
---

# H3 Motion Context

## 出来ること

- MiniMax H3のクリップ間で前クリップのlatentを引き継ぎ、映像と音声を連結するComfyUIカスタムノードです。READMEは、Nexusでモデル・プロンプト・クリップ連結・アップスケール・動画作成をまとめて扱えると説明しています。Storyモードでは、アイデアからLLMが連続するクリップ用の脚本・プロンプトを生成すると記載されています。

## 目的・背景

- READMEによると、画像にデコードして再エンコードする代わりに前クリップの末尾をlatentから取り出して引き継ぎ、音声も接続位置より前の音を含む区間を使って連続させる設計です。色ずれや軟化、音声が新しいテイクのようになる問題を避けることを意図すると作者は説明しています。

## 依存関係

- ComfyUIが必要です。アップスケール、GGUFモデル、Sage Attention、RefModsなど一部の選択肢は別のノードパックやモデルが必要とREADMEに記載されています。

## 実行条件

- README記載の要件はComfyUI 0.34.0以降です。バージョン0.3.1はそれ以前でも動作するとREADMEにあります。Nexusの一部機能はNodes 2.0で動作しません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのフォルダーを`ComfyUI/custom_nodes/`に置いてComfyUIを再起動します。Nexusをキャンバスに追加し、モデル類を選択してプロンプトを入力し、Run/Re-rollを実行します。Approveで次のクリップを作るか、Chainで連続生成します。必要に応じてUpscale、Create movieを実行します。

## 変更履歴

- 2026-12-25: 初回登録
