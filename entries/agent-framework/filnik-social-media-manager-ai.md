---
name: "AI Social Media Manager"
genre: "agent-framework"
url: "https://github.com/filnik/social-media-manager-AI"
repo: "filnik/social-media-manager-AI"
license: "MIT"
stars: 13
language: "unknown"
created: "2026-02-14"
updated: "2026-12-13"
forks: 1
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 991
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明と効果は作者による記述で、独立した実用性・再現性の確認はない。元投稿の「6 Grok Bots」「$0 in agency fees」という説明は、このREADMEが示すClaude Code向け構成と一致しないため採用説明には含めない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/itsak1to/status/2132616692366704759"]
fetched_at: "2026-12-26T17:42:28.578679+00:00"
---

# AI Social Media Manager

## 出来ること

- READMEによると、Claude Codeでブランドの音声・トーン・対象者情報を参照し、LinkedIn投稿、Reels/TikTok/YouTube向け動画台本、LinkedInカルーセル、コンテンツ案、他市場の投稿を参考にしたアイデアの再構成を行う。ブランド設定用の`/create-brand`もあり、資料からの設定、対話形式、両者を組み合わせる方法が説明されている。

## 目的・背景

- READMEは、単一のプロンプトではなく、ブランド資料、対象者ペルソナ、専門家プロフィール、テンプレートを使ってブランドに沿ったコンテンツを作ることを目的としていると説明する。

## 依存関係

- READMEに明記されている利用先はClaude Code。その他の依存関係は添付READMEから確認できない。

## 実行条件

- READMEのQuick Startでは、リポジトリをcloneし、Claude Codeで開き、`/create-brand`でブランドを設定してからスキルを実行する手順が示されている。OS、Claude Codeの必要バージョン、アカウントやAPI利用条件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：リポジトリをcloneしてディレクトリに移動し、`claude`を起動。`/create-brand "your-brand"`でブランドを設定し、`/linkedin-post "a topic you care about"`などのスキルを実行する。

## 変更履歴

- 2026-12-26: 初回登録
