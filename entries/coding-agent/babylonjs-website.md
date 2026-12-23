---
name: "Babylon.js Website"
genre: "coding-agent"
url: "https://github.com/BabylonJS/Website"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。ライセンスとCopilotの利用料金・利用条件は添付READMEから確認できない。対応自然言語も不明。 GitHub APIでライセンスを確認できていません。"
repo: "BabylonJS/Website"
stars: 219
forks: 253
open_issues: 0
size_kb: 1731292
language: "JavaScript"
created: "2014-03-29"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 17
commits_90d: 63
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2122849770792419693"]
fetched_at: "2026-12-23T08:50:28.960146+00:00"
---

# Babylon.js Website

## 出来ること

- EleventyとNunjucksで構成されたサイトのページをJSONのブロック設定から生成する。READMEではCopilotによるホームページ、仕様一覧、デモ一覧の更新と画像の代替テキスト作成を説明している。

## 目的・背景

- 共通テンプレートと再利用可能なブロックでページを管理する。READMEによると、Copilotのスキルはブログ記事と既存内容を比較し、変更計画を提示して利用者の確認を待つ。

## 依存関係

- READMEに記載された構成要素はEleventy、Nunjucks、npm。自動更新にはGitHub Copilotのスキルとブログ記事のMarkdownが使われる。

## 実行条件

- 依存関係をnpmでインストールする。開発サーバーは npm start、ビルドは npm run build。ホームページ更新には画像を用意し、npm run process-images を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. npm install を実行する。
2. ブログ記事を .github/blog_post/BlogPost.md に保存する。
3. ホームページ更新では画像を .github/raw_images/ に配置し、npm run process-images を実行する。
4. Copilot Chatで「Update the homepage with new features from the blog post.」と依頼する。
5. 提示された計画を確認して変更を承認し、npm start でプレビューする。

## 変更履歴

- 2026-12-23: 初回登録
