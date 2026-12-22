---
name: "unstoppable-grokbot"
genre: "agent-framework"
url: "https://github.com/chuplung/unstoppable-grokbot"
repo: "chuplung/unstoppable-grokbot"
license: "MIT"
stars: 62
language: "Python"
created: "2026-12-11"
updated: "2026-12-11"
forks: 10
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 7190
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2134212428250403233"]
fetched_at: "2026-12-22T10:17:05.979087+00:00"
---

# unstoppable-grokbot

## 出来ること

- 公式READMEによると、GrokBot間で共有するメモリを用意し、ユーザーの訂正をルールとして保存して各Botのタスクで参照する仕組みです。レシピや事実、未完了作業の保存、職種別ルールパック、ChatGPT・Claude・Geminiからの情報移行、メモリ内容を確認するページも説明されています。READMEは、週次利用上限そのものは増やさないとしています。

## 目的・背景

- READMEは、GrokBotごとに記憶が分かれており、別のBotへ同じことを教え直す必要があることや、制限到達時に作業が中断することを課題として挙げています。共有メモリで訂正や作業の続きを他のBotにも引き継ぐことを目的としています。

## 依存関係

- READMEは「Plain Python, no dependencies」と説明しています。

## 実行条件

- READMEに記載された開始方法は、GrokBotへリポジトリのGROKBOT.mdを読み、ASKと示された各手順の前に確認するよう指示することです。READMEはPCへのインストール、キー、アカウントは不要と述べ、メモリファイルはBotのコンピューター上に置かれ、プログラムはオンラインへ接続しないと説明しています。GrokBotの利用環境や利用可能条件の詳細はREADME本文からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GrokBotに「Set up the shared brain from github.com/chuplung/unstoppable-grokbot. Read GROKBOT.md there and follow it. Ask me before each step marked ASK.」と送ります。READMEには、ChatGPT・Claude・Geminiから移行する場合、MOVE.mdのプロンプトを元のAIに入力し、返された情報をGrokBotへ送る手順も記載されています。

## 変更履歴

- 2026-12-22: 初回登録
