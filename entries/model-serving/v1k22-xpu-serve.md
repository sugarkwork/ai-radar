---
name: "xpu-serve"
genre: "model-serving"
url: "https://github.com/v1k22/xpu-serve"
flags: ["unverified"]
risk_notes: "提示されたREADMEの範囲では、導入手順の全体、依存関係、必要なOS・ドライバー条件は確認できません。README記載の機能・性能に関する説明は作者側の記述で、独立実測ではありません。"
repo: "v1k22/xpu-serve"
stars: 22
forks: 2
open_issues: 0
size_kb: 18540
language: "C++"
created: "2026-11-06"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132220296018973117"]
fetched_at: "2026-12-26T23:06:48.896006+00:00"
---

# xpu-serve

## 出来ること

- Intel GPUで言語モデル、埋め込みモデル、画像生成モデルなどを動かす推論エンジン。READMEではOpenAI互換のチャット・補完API、Anthropic Messages API、OCR、画像入力、音声認識、音声合成、画像生成、ロボットポリシーAPIなどを説明しています。対応モデルや機能の詳細はREADME記載の範囲に基づきます。

## 目的・背景

- モデルコード、推論エンジン、トークナイザー、チャットテンプレート、OpenAI互換サーバーを1つのリポジトリとバイナリにまとめ、SYCLバックエンド経由でIntel GPU上で計算する実験的エンジンと説明されています。

## 依存関係

- READMEはIntel GPU向けSYCLバックエンドを挙げています。その他の依存関係は提示されたREADMEの範囲では確認できません。

## 実行条件

- READMEではIntel GPUでの実行を対象とし、Arc Pro B60やArc B390の例を記載しています。必要なOS、ドライバー、ツールチェーンなどの条件は提示された範囲では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにはモデルごとのコマンドをmodel_recipes.mdに掲載しているとの案内があります。提示されたREADMEには、ビルドやインストールを含む一連の導入手順はありません。

## 変更履歴

- 2026-12-26: 初回登録
