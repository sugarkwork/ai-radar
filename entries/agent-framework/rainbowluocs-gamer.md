---
name: "Gamer"
genre: "agent-framework"
url: "https://github.com/RainBowLuoCS/Gamer"
flags: ["unverified"]
risk_notes: "READMEではStreaming-vLLMの実装と利用手順は今後の公開予定。評価結果は著者の報告。具体的な起動コマンド、必要な計算資源、依存パッケージの版は提供READMEから確認できない。"
repo: "RainBowLuoCS/Gamer"
stars: 1747
forks: 33
open_issues: 7
size_kb: 94971
language: "unknown"
created: "2026-10-30"
updated: "2026-11-16"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122571953206636575"]
fetched_at: "2026-12-22T14:39:58.358632+00:00"
---

# Gamer

## 出来ること

- 画面画像と操作履歴、タスク指示、永続メモリを使い、キーボードとマウスの次の操作を選択する。著者はHonkai: Star Railのサイドクエスト2件とミニゲーム7種類で評価し、RL版のスコアをそれぞれ80.0%、83.6%、49.7%と報告している。

## 目的・背景

- 長時間のタスクで文脈が途切れる問題に対応するため、継続事前学習、教師あり微調整、オンライン強化学習を組み合わせる。重要な判断時に推論し、完了目標や失敗した試行をメモリに保存する設計。

## 依存関係

- Streaming-vLLMを推論バックエンドとして説明しているが、READMEでは実装の公開を予告している。インストールに必要な依存パッケージと版は不明。

## 実行条件

- 方策には画面観測、ゲーム操作規則、タスク指示、直近の観測・操作、メモリを与える。環境バックエンドはタスク初期化と報酬検証に内部状態を利用する。対応OSと必要GPU容量は提供READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのMethod OverviewでCPT、SFT、TA-GRPOの順に学習構成を確認できる。モデルへのリンクはREADME上部のModelsから参照できる。提供READMEには実行可能な起動コマンドの記載がなく、動作開始までの手順は確定できない。

## 変更履歴

- 2026-12-22: 初回登録
