---
name: "wechat-windows-versions"
genre: "other"
url: "https://github.com/tom-snow/wechat-windows-versions"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は長年のWindows版のほぼすべてを保存したと述べる一方、READMEの収集対象は3.x以前に限定されている。 元投稿は長年のバージョンをほぼ保存したと述べているが、READMEが示す収集対象はWindows版WeChat 3.x以前。各版の網羅性、インストーラーの利用条件・再配布条件、ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
repo: "tom-snow/wechat-windows-versions"
stars: 3387
forks: 530
open_issues: 8
size_kb: 23
language: "Shell"
created: "2022-01-29"
updated: "2025-12-20"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/bkdgiffug/status/2125758434800959994"]
fetched_at: "2026-12-29T19:48:45.708694+00:00"
---

# wechat-windows-versions

## 出来ること

- Windows版WeChatの3.x以前のインストーラーを収集・保存するリポジトリ。READMEによると、GitHub Actionsで最新版インストーラーを自動取得し、ハッシュを計算してリポジトリに反映する。

## 目的・背景

- Windows版WeChatの過去バージョンを収集する。READMEは、3.5.0.46未満のバージョンについて、取得した一部がWeb Archive由来だと説明している。

## 依存関係

- 収集の自動化にはGitHub Actionsを使用するとREADMEに記載されている。その他の依存関係は不明。

## 実行条件

- 収集対象はWindows版WeChat 3.x以前。個々のインストーラーの対応Windowsバージョンや動作条件はREADMEからは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを開き、公開されているバージョン情報を確認する。各インストーラーの入手方法や利用条件は個別に確認する。

## 変更履歴

- 2026-12-29: 初回登録
