---
name: "minimax-h3-mac"
genre: "video-gen"
url: "https://github.com/Argus-AiTeam/minimax-h3-mac"
repo: "Argus-AiTeam/minimax-h3-mac"
license: "Apache-2.0"
stars: 61
language: "Python"
created: "2026-08-10"
updated: "2026-08-12"
forks: 10
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 13575
archived: false
flags: ["unverified"]
risk_notes: "README記載の生成結果、速度、メモリ使用量、チェックサム等はリポジトリ作者の報告であり、独立した再現確認はしていない。記載の実行条件はApple Silicon Mac、Python 3.12、Hugging Face CLI認証、ffmpeg等。MiniMax-H3 Licenseの確認・受諾が必要とREADMEに記載されている。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2136086141191193019"]
fetched_at: "2026-12-24T15:37:13.059794+00:00"
---

# minimax-h3-mac

## 出来ること

- Apple Silicon Mac上でMiniMax-H3をMLXで動かし、テキストから音声付き動画を生成する手順を提供する。READMEでは、原始BF16重みをブロック単位でストリーミングする経路と、校准INT8 DiTを使う経路を説明している。

## 目的・背景

- READMEは、モデル全体をメモリに載せず、計算中の重みだけをロードすることで、限られた統合メモリのMacで大規模モデルを実行する構成を説明している。

## 依存関係

- READMEの導入手順ではPython 3.12の仮想環境、requirements.txt、ffmpeg、huggingface_hubを使用する。モデル資産の取得にはHugging Face CLIを使い、Hugging Faceでの認証手順とMiniMax-H3 Licenseの確認・受諾を記載している。

## 実行条件

- READMEの実測例はApple M4 Pro搭載MacBook Pro、統合メモリ24GB。BF16経路ではMiniMax-H3のモデル資産とLightX2Vの768p BF16 Turboを取得し、scripts/generate.pyに低メモリ・ブロックストリーミング等のオプションを指定する。READMEには別のApple Silicon機種での性能保証は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に沿ってリポジトリをcloneし、Python 3.12仮想環境を作成してrequirements.txtをインストール、ffmpegを導入する。Hugging Face CLIで認証後、MiniMax-H3とLightX2V Turboの資産を取得し、scripts/generate.pyを--low-memory、--stream-blocks、--stream-block-group-size 2等とともに実行する。詳細なコマンドと解像度・時間の設定例はREADMEを参照。

## 変更履歴

- 2026-12-24: 初回登録
