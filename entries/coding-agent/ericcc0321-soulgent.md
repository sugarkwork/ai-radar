---
name: "Soulgent"
genre: "coding-agent"
url: "https://github.com/Ericcc0321/soulgent"
repo: "Ericcc0321/soulgent"
license: "MIT"
stars: 38
language: "Swift"
created: "2026-10-27"
updated: "2026-10-27"
forks: 3
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 64439
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/shenxiankk/status/2125259900179906653"]
fetched_at: "2026-12-28T03:54:36.231974+00:00"
---

# Soulgent

## 出来ること

- エージェントセッションをキャラクターとして表示し、作業中・報告待ち・人の判断待ちなどの状態を見渡せる。Seaviewではチームごとに島へ配置し、判断待ちのセッションを机の前に並ばせる。OfficeとDuty Roomはチーム分けのない表示。Soulgent AppはiPhoneのホーム画面に追加できるモバイルWebアプリで、セッションへの返信機能はOrcaとの連携で説明されている。

## 目的・背景

- 作者は、Claude Code、Codexなどの長時間稼働セッションが増えると、どのセッションが何をしているか把握しにくくなる問題に対して、各セッションを視覚的なキャラクターとして表示する目的を説明している。これはREADME内の作者による説明で、独立した効果検証ではない。

## 依存関係

- READMEはSoulgent Appについて、Mac上でDockerを使って実行すると説明している。セッションへのクリック移動やスマートフォンからの返信はOrcaとの連携機能として記載されている。その他の依存関係は確認できる範囲のREADME本文に記載がない。

## 実行条件

- READMEではSoulgent for Macをネイティブなメニューバーアプリとし、ソースからビルドすると説明している。Soulgent AppはMac上でDocker実行するモバイルWebアプリ。Seaviewを含む画面の表示・連携条件の詳細は、確認できる範囲のREADME本文だけでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明では、Soulgent for Macは`app/`にありソースからビルドする。Soulgent Appは`webapp/`にあり、Mac上でDockerを使って実行し、iPhoneのホーム画面に追加して使う。具体的なコマンドや設定値は確認できる範囲のREADME本文にない。

## 変更履歴

- 2026-12-28: 初回登録
