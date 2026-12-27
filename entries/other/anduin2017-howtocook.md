---
name: "程序员做饭指南（HowToCook）"
genre: "other"
url: "https://github.com/Anduin2017/HowToCook"
repo: "Anduin2017/HowToCook"
license: "Unlicense"
stars: 105098
language: "unknown"
created: "2020-02-29"
updated: "2026-12-27"
forks: 11257
open_issues: 470
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 20
size_kb: 526042
archived: false
flags: ["unverified"]
risk_notes: "README記載のローカル起動例には既定のユーザー名・パスワード（admin / Admin@123456!）が含まれる。レシピ件数373は元投稿者の記述で、提示されたREADMEでは確認できない。READMEから日本語対応は確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2125042467313426471"]
fetched_at: "2026-12-27T19:46:06.887233+00:00"
---

# 程序员做饭指南（HowToCook）

## 出来ること

- READMEによると、菜谱をWebサイトで閲覧でき、野菜料理・肉料理などのレシピと、洗い物、食品安全、電子レンジ、下処理などの調理ガイドを掲載しています。元投稿者は、Web版に373件を収録し、食材・料理名・難易度で検索できると紹介していますが、この件数と検索機能は提示されたREADMEでは確認できません。

## 目的・背景

- 作者は、一般的なレシピの書き方が一定せず材料が途中で出てくることがあるため、手順を明確で正確に整理し、家庭で料理する人に使いやすくする目的を説明しています。コミュニティで維持するオープンソースプロジェクトとして、貢献も募集しています。

## 依存関係

- Web版をローカルで動かす場合、READMEではDockerのインストールを前提としています。

## 実行条件

- README記載のDocker例は `docker pull aiursoft/howtocookviewer` の後、`docker run -d -p 5000:5000 aiursoft/howtocookviewer` を実行します。既定のユーザー名とパスワードは `admin` と `Admin@123456!`、起動後30分以内に自動インデックスされるとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `https://howtocook.aiursoft.com/` を開いてレシピを閲覧します。2. ローカル配置する場合はDockerを用意し、README記載のpullとrunコマンドを実行します。

## 変更履歴

- 2026-12-27: 初回登録
