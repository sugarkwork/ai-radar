---
name: "zoomin"
genre: "3d-motion"
url: "https://github.com/qualixar/zoomin"
repo: "qualixar/zoomin"
license: "unknown"
stars: 2
language: "JavaScript"
created: "2026-12-25"
updated: "2026-12-25"
forks: 1
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 14254
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・生成例は作者側の説明であり、独立した動作確認は未実施。リポジトリAPIではライセンスがunknown。READMEのMITバッジとライセンス本文の内容は、この入力資料だけでは照合できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2137443438278701285"]
fetched_at: "2026-12-28T10:54:15.824602+00:00"
---

# zoomin

## 出来ること

- Claude Code、Codex、Antigravityなどのコーディングエージェントに指示し、回転・再生・分解・ズームができる3D解説モデルを生成するためのskill。READMEは、ソースを調べてコードからモデルを作り、部品の干渉や浮きを測定し、単体のHTMLファイルとして渡すと説明している。

## 目的・背景

- 平面図と矢印による説明に代えて、仕組みを動かして観察できる3D解説を作ることを目的としている、とREADMEは説明している。

## 依存関係

- README記載の導入手順ではNode.js 22以降が必要。利用するコーディングエージェントは、Claude Code、Codex、Antigravity、Gemini CLIのいずれか。エージェント側で通常必要となるプランまたはAPIキーが必要と記載されている。

## 実行条件

- READMEではChrome、Edge、Chromiumのいずれかを要求している。生成物は単体HTMLで、インターネット接続なしで開けると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22以降とChrome、EdgeまたはChromiumを用意する。2. 利用するエージェントに合わせて `npx skills add qualixar/zoomin -g -a codex -y` などを実行する。3. 新しいセッションで `/zoomin how my stomach works` と入力する。Codexの場合は `$zoomin how my stomach works`。

## 変更履歴

- 2026-12-28: 初回登録
