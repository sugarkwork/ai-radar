---
name: "LitMuse"
genre: "coding-agent"
url: "https://github.com/wjgoarxiv/litmuse"
repo: "wjgoarxiv/litmuse"
license: "MIT"
stars: 1
language: "JavaScript"
created: "2026-10-21"
updated: "2027-01-01"
forks: 0
open_issues: 0
commits_30d: 88
commit_cadence: "daily"
commits_90d: 100
size_kb: 47767
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138832622214103122"]
fetched_at: "2027-01-01T12:47:27.932679+00:00"
---

# LitMuse

## 出来ること

- READMEによると、Muse Codeで依頼文の先頭に`lit`を付けると、完了条件の記述、テストの追加・実行、確認結果と未確認事項の報告を促す。status cardで作業段階を表示し、helper agentsやscriptsを利用する。hooksとagentsは利用者が承認するまで実行されない。

## 目的・背景

- READMEは、テスト未実行のまま完了扱いになることや、新しいセッションでプロジェクトの説明をやり直すことを課題として挙げ、作業の確認内容を明示するMuse Code向けアドオンとして説明している。これらは作者による製品説明であり、独立した評価ではない。

## 依存関係

- README記載の導入条件はNode.js 20以上と、少なくとも一度サインイン済みのMuse Code。追加のskills packを導入する場合はgitとmuseがPATHに必要とされる。

## 実行条件

- README記載の導入コマンドは`npx @litfamily/litmuse@latest install`。導入後はMuseを再起動し、プロジェクトを開いて依頼文の先頭に`lit`を付ける。hooksやagentsの承認はインストーラーで確認され、承認しない場合は有効にならない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `npx @litfamily/litmuse@latest install`を実行し、最初の「Approvals」質問で`y`を入力する。続く質問に回答してMuseを終了・再起動し、プロジェクト内で依頼文の先頭に`lit`を付ける。書き込み予定の確認には`npx @litfamily/litmuse@latest install --dry-run`を使う。

## 変更履歴

- 2027-01-01: 初回登録
