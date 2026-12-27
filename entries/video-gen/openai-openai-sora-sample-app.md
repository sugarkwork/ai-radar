---
name: "Sora Video API sample app"
genre: "video-gen"
url: "https://github.com/openai/openai-sora-sample-app"
repo: "openai/openai-sora-sample-app"
license: "MIT"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 対象リポジトリはopenai/openai-sora-sample-appだが、READMEのclone手順はopenai/sora-starter-appを指定しており、取得先が一致しない。 READMEのclone手順は別のリポジトリURL（https://github.com/openai/sora-starter-app）を示している。対象リポジトリとの関係はREADMEだけでは確認できない。Sora Video APIはREADME記載時点で限定提供とされ、利用にはアクセス承認とAPIキーが必要。"
stars: 104
forks: 54
open_issues: 2
size_kb: 761
language: "TypeScript"
created: "2025-10-09"
updated: "2025-12-16"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/tetumemo/status/2132109543035588649"]
fetched_at: "2026-12-27T00:40:02.748020+00:00"
---

# Sora Video API sample app

## 出来ること

- Sora Video APIを使い、テキストプロンプトや任意の画像入力から動画を生成・リミックスするNext.jsサンプルアプリ。複数バリエーションの投入と進捗の自動確認、プロンプト最適化、gpt-image-1による入力画像の生成、生成結果のプレビュー・ダウンロード・再試行に対応するとREADMEに記載されている。

## 目的・背景

- Soraを使った動画体験を構築するためのカスタマイズ可能な出発点として提供されている。

## 依存関係

- Next.js、OpenAI SDK、Sora Video APIを使用。READMEの手順ではnpm installで依存関係を導入する。

## 実行条件

- READMEではSora Video APIへのアクセス承認とOPENAI_API_KEYの設定が必要とされている。APIは限定提供と記載。npm run devで起動する手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- APIアクセスを取得し、OPENAI_API_KEYを環境変数またはプロジェクトルートの.env.localに設定する。README記載のclone先は対象URLと異なるため、対象リポジトリを取得した後、プロジェクトルートでnpm install、npm run devを実行する。

## 変更履歴

- 2026-12-27: 初回登録
