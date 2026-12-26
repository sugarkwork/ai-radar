---
name: "social-skills"
genre: "coding-agent"
url: "https://github.com/mehulkundu/social-skills"
repo: "mehulkundu/social-skills"
license: "MIT"
stars: 0
language: "Python"
created: "2026-10-21"
updated: "2026-11-02"
forks: 0
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 378
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はGrok Botsとして紹介しているが、対象リポジトリのREADMEはClaude Codeプラグインとして導入する手順を示している。Grok対応はREADMEで確認できない。 元投稿はGrok Botsを挙げていますが、このリポジトリのREADMEはClaude Codeプラグインとして案内しています。Grokでの利用は確認できません。README記載の機能・効果は作者の説明で、独立した動作確認はしていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/itsak1to/status/2132616692366704759"]
fetched_at: "2026-12-26T17:42:58.259668+00:00"
---

# social-skills

## 出来ること

- READMEによると、X・LinkedIn・Instagram・YouTube向けの計50スキルを収録。投稿案や動画スクリプトの作成、週次計画、既存投稿の再利用、アカウントや投稿の監査などを行う。作者は、投稿内容は下書きとして作成し、投稿操作は行わないと説明している。

## 目的・背景

- AIエージェントに複数のソーシャルメディア作業を行わせるためのClaude Codeプラグイン群。READMEでは、利用者自身の過去投稿から作るvoice.mdを使い、本人の声に合わせた下書きを作る設計としている。

## 依存関係

- README記載では、利用にはClaude Codeが必要。付属のPythonスクリプトはPython 3で動作し、追加依存関係はないとされている。

## 実行条件

- READMEの導入手順はターミナルからinstall.shを実行する方法、またはClaude Code内でマーケットプレイスを追加してプラグインをインストールする方法。導入後にClaude Codeを再起動するか /reload-plugins を実行する。READMEはAPIキーやログインは不要と説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeを用意し、README記載の install.sh をターミナルから実行する。特定プラットフォームだけ導入する場合は、スクリプトに x、linkedin などの対象を指定する。導入後、Claude Codeで /x-post、/li-post、/ig-reel、/yt-script などを使う。

## 変更履歴

- 2026-12-26: 初回登録
