---
name: "Building a Coding Agent From Scratch"
genre: "coding-agent"
url: "https://github.com/itsdecodingai/building-a-coding-agent-from-scratch-course"
repo: "itsdecodingai/building-a-coding-agent-from-scratch-course"
license: "Apache-2.0"
stars: 1442
language: "Python"
created: "2026-06-19"
updated: "2026-10-24"
forks: 331
open_issues: 10
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 23
size_kb: 67670
archived: false
flags: ["unverified"]
risk_notes: "READMEは実行費用を「$0」と表示していますが、セットアップではLLM APIキーの設定を求めています。実際の料金や無料利用条件はREADMEだけでは確認できません。依存パッケージのバージョンや対応OSも明記されていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ryrenz/status/2137353962957283577"]
fetched_at: "2026-12-28T11:13:45.483156+00:00"
---

# Building a Coding Agent From Scratch

## 出来ること

- READMEによると、コードエージェントのループを実装し、ツール、スキル、権限、サンドボックス、メモリ、コンテキスト圧縮、セッション記録・再生、遠隔実行、サブエージェント、評価を含むハーネスを学べます。完成版にはTUIとModal上のリモート実行構成が記載されています。これらはREADMEの説明であり、個別の機能を独立検証したものではありません。

## 目的・背景

- READMEでは、モデルを変えずにハーネスを変えた実験でコーディングエージェントの順位が向上した例を挙げ、エージェントの構成要素を一から学ぶコースとして説明しています。実験の詳細や結果はREADME内の引用先に依存します。

## 依存関係

- READMEにある起動例は `make install` の後、`.env` にLLM APIキーを設定し、`uv run decode` を実行します。READMEではGemini、OpenRouter、ModalをLLMプロバイダーとして挙げています。具体的な依存パッケージのバージョンはこの資料から確認できません。

## 実行条件

- READMEの起動手順はGitでリポジトリを取得し、`make install`、`.env` へのLLM APIキー設定、`uv run decode` の順です。OSや必要なランタイムのバージョンはREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の例では、リポジトリをcloneしてディレクトリに移動し、`make install` を実行します。`.env.example` を `.env` にコピーしてLLM APIキーを設定し、`uv run decode` で起動します。TUIで `/demo-` と入力するとデモを選べるとREADMEは説明しています。

## 変更履歴

- 2026-12-28: 初回登録
