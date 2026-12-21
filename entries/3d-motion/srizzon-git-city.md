---
name: "Git City"
genre: "3d-motion"
url: "https://github.com/srizzon/git-city"
flags: ["unverified"]
risk_notes: "README内のローカルGitHubログイン設定には、開発用ログインとOAuth設定の説明が混在している。OAuthを利用する場合の必須設定は不明。"
repo: "srizzon/git-city"
stars: 6026
forks: 290
open_issues: 31
size_kb: 42807
language: "TypeScript"
created: "2026-02-20"
updated: "2026-12-10"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134622845435088966"]
fetched_at: "2026-12-21T00:01:39.777752+00:00"
---

# Git City

## 出来ること

- READMEによると、GitHubユーザーをピクセルアートの建物として表示する。都市の自由飛行、プロフィール閲覧、建物の装飾、ユーザー間の比較、共有用画像の出力を備える。

## 目的・背景

- 貢献数を建物の高さ、公開リポジトリ数を幅、スター数を窓の明るさに反映する。Three.jsのインスタンス描画とLODで遠景の形状を簡略化する。

## 依存関係

- Next.js 16、Three.js、React Three Fiber、drei、Supabase、Tailwind CSS v4。ローカルSupabaseにはコンテナランタイムとSupabase CLIが必要。

## 実行条件

- 環境変数を設定して起動する。ローカルバックエンドではSupabaseアカウントとGitHub OAuthアプリは不要とREADMEに記載。主要コードはAGPL-3.0、トレーラーキットはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、npm installを実行する。.env.exampleを.env.localにコピーする。ローカル構成ではsupabase startとsupabase statusを実行し、表示されたURLとキーを対応する環境変数に設定する。GITHUB_TOKENも設定し、npm run devで起動する。

## 変更履歴

- 2026-12-21: 初回登録
