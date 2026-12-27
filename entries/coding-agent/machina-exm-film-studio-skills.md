---
name: "Film Studio Skills"
genre: "coding-agent"
url: "https://github.com/machina-exm/film-studio-skills"
repo: "machina-exm/film-studio-skills"
license: "unknown"
language: "unknown"
archived: false
flags: ["unverified"]
risk_notes: "「数百万ドル規模のAI映画制作で使われる手法」や一貫性向上などの効果はREADMEの作者説明で、独立検証は確認できていない。対応モデル、必要な実行環境・依存関係、ライセンスの詳細はREADMEに記載がない。 GitHub APIでライセンスを確認できていません。"
stars: 210
forks: 32
open_issues: 1
size_kb: 2552
created: "2026-08-14"
updated: "2026-08-14"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/pas_pino0620/status/2131499258251776154"]
fetched_at: "2026-12-27T16:13:54.285448+00:00"
---

# Film Studio Skills

## 出来ること

- READMEでは、7つのスキルを順に使い、企画や脚本から生成用のショットプロンプトを準備する構成を説明している。順序は setup → studio-init → film-breakdown → reference-board → asset-passport → stress-test → shot-prompt。各段階で設定、プロジェクト用フォルダー、ショットカード、ビジュアル資料、アセット記述、反復性テスト、プロンプトと生成ログを扱う。

## 目的・背景

- READMEは、動画生成の間でキャラクターなどの見た目が変わる問題に対し、参照資料やアセット記述、確認ゲート、ファイル管理を制作手順に組み込む目的を掲げている。効果の説明は作者によるもので、独立した実用検証は確認できていない。

## 依存関係

- READMEには具体的な依存パッケージや必要なモデルの記載がない。利用する画像・動画モデルはsetupで利用者に確認すると説明されている。

## 実行条件

- READMEはClaude Code、Codex、Hermes、OpenCodeへのスキル導入方法を記載している。各環境の詳細なバージョン要件やOS要件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstall表に従い、対応ハーネスで `npx skills add <this-repo>` を実行して7つのスキルを選ぶ（Hermesは `hermes skills tap add <this-repo>` も記載）。または `skills/` 内の7フォルダーをハーネスのスキルディレクトリーへコピーする。導入後、7つのスキル名が表示されることを確認して `setup` を実行する。

## 変更履歴

- 2026-12-27: 初回登録
