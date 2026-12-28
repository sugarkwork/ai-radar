---
name: "mlx-serve"
genre: "model-serving"
url: "https://github.com/raspoli/mlx-serve"
flags: ["unverified"]
risk_notes: "READMEでは日本語を含む対応言語の範囲は確認できません。Ollamaより高いスループットやメモリ効率を得るという比較主張はREADMEの記述であり、独立した測定結果は確認していません。"
repo: "raspoli/mlx-serve"
stars: 24
forks: 6
open_issues: 0
size_kb: 346
language: "Python"
created: "2026-03-31"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 9
commits_90d: 10
commit_cadence: "weekly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/TheArthiAI/status/2130457819962888477"]
fetched_at: "2026-12-28T21:39:50.381141+00:00"
---

# mlx-serve

## 出来ること

- Apple Silicon上でMLXモデルをオンデマンドに切り替えるローカル推論サーバーです。READMEによると、text、vision、embedding、TTS、STT、decisionの6種類を扱い、OpenAI互換APIを提供します。設定したモデルへリクエストすると、前のモデルをアンロードして切り替える構成です。

## 目的・背景

- READMEでは、統合メモリの制約に合わせて一度に1モデルをロードし、textとvisionモデルをサブプロセスで分離してアンロード時にメモリを解放する設計と説明しています。自動アンロードの既定タイムアウトは10分と記載されています。

## 依存関係

- README記載のモデルバックエンドは、textがmlx-lm、visionがmlx-vlm、embeddingがmlx-embeddings、TTSがmlx-audio、STTがmlx-whisper、decisionがlaya_mlxです。decisionは外部サーバーをcommandで起動する構成にも対応すると記載されています。

## 実行条件

- README記載の要件はApple Silicon搭載Mac（M1以降）、macOS 13以降、Python 3.11以降です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、`pip install mlx-serve[all]`で導入し、`mlx-serve init`で設定を生成、`models.yaml`にモデルを記載してから`mlx-serve start`で起動する手順です。用途別にextrasを選ぶインストール例も掲載されています。

## 変更履歴

- 2026-12-28: 初回登録
