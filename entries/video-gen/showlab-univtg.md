---
name: "UniVTG"
genre: "video-gen"
url: "https://github.com/showlab/UniVTG"
repo: "showlab/UniVTG"
license: "MIT"
stars: 383
language: "Python"
created: "2023-05-27"
updated: "2024-05-08"
forks: 31
open_issues: 21
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 23760
archived: false
flags: ["unverified"]
risk_notes: "投稿文の「20-repo」構成、チャット急増・叫び声・笑い声・顔映像の反応検出と自動ランキングは、添付READMEでは確認できません。READMEに記載された機能との対応は未確認です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2124892344566583475"]
fetched_at: "2026-12-27T15:24:50.253714+00:00"
---

# UniVTG

## 出来ること

- 動画内のテキストに対応する時間区間の検索、ハイライト検出、動画要約に使う動画・言語モデルです。READMEには、配布チェックポイントを使った動画推論の手順があります。

## 目的・背景

- 多様な時間注釈を統合した動画の時間的グラウンディングを目指す研究プロジェクトです。投稿で挙げられたチャットや音声反応からの自動クリップ候補抽出との関係は、READMEから確認できません。

## 依存関係

- READMEは環境とデータセットの準備を`install.md`に案内しています。README本文だけでは依存パッケージの詳細は確認できません。

## 実行条件

- README記載の例では、チェックポイントを`results/omni`に置き、`python3 main_gradio.py --resume ./results/omni/model_best.ckpt`を実行します。作者は単一GPUで4GB未満のメモリで実行できると記載していますが、独立した実機確認はありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `install.md`を参照して環境とデータセットを準備する。
2. README記載のGoogle Driveからチェックポイントを取得して`results/omni`に置く。
3. `python3 main_gradio.py --resume ./results/omni/model_best.ckpt`を実行する。

## 変更履歴

- 2026-12-27: 初回登録
