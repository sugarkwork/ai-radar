---
name: "Blip"
genre: "coding-agent"
url: "https://github.com/DoubleV840/blip"
repo: "DoubleV840/blip"
license: "MIT"
stars: 5
language: "TypeScript"
created: "2026-11-12"
updated: "2026-11-14"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 13
size_kb: 986
archived: false
flags: ["unverified"]
risk_notes: "Claude CodeのプラグインAPIはREADMEでearly accessとされ、変更される可能性がある。動作確認はREADME記載の作者情報であり、ここでは独立検証していない。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/RoundtableSpace/status/2121834327977644326"]
fetched_at: "2026-12-17T17:28:12.041066+00:00"
---

# Blip

## 出来ること

- Claude Codeの返信をいったん保持し、プロンプト上に毎秒30フレームで1文字ずつ表示する。各文字に重ならない効果音を付け、句読点で間を取り、質問文では音程を上げるとREADMEに説明がある。音声は9種類の内蔵音声とコミュニティ音声から選べる。速度、音量、音程、効果音の有効・無効、タイプライター表示の切替、個人用音声の指定などのコマンドがある。

## 目的・背景

- Claude Codeの応答をRPGキャラクターのように表示・再生するプラグインとして公開されている。

## 依存関係

- Claude Codeのプラグイン機能を使用する。Linuxではpw-play、paplay、aplayのいずれかを利用する要件が記載されている。コミュニティ音声の取得にはネットワークを使用する。

## 実行条件

- READMEは最近のClaude Codeを要件として挙げ、2.1.322でテストしたと記載。対応環境はmacOS、Linux（pw-play、paplay、aplayのいずれか）、Windows（PowerShell経由）。Claude Codeデスクトップアプリでは「+」→「Plugins」→「Add marketplace」でDoubleV840/blipを追加し、プラグインを追加する手順がある。プラグインAPIはearly accessで変更される可能性があるとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで `/plugin install blip --marketplace DoubleV840/blip` を実行する。導入後、Claudeに依頼すると返信がタイプライター表示され、効果音が再生される。音声の選択は `/blip voice`、速度変更は `/blip speed slow`・`normal`・`fast`。

## 変更履歴

- 2026-12-17: 初回登録
