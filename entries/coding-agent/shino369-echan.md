---
name: "echan"
genre: "coding-agent"
url: "https://github.com/shino369/echan"
repo: "shino369/echan"
license: "unknown"
stars: 71
language: "JavaScript"
created: "2026-12-14"
updated: "2026-12-22"
forks: 6
open_issues: 1
commits_30d: 43
commit_cadence: "daily"
commits_90d: 43
size_kb: 4596
archived: false
flags: ["unverified"]
risk_notes: "unverified。実用・再現性は未確認。LinuxはREADMEで未テスト。コードのライセンスは投稿でMITとされるが、添付READMEだけでは確定できない。E-chanモデルは個人の非商用ローカル利用限定。agyには承認フックがない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135675366547292366"]
fetched_at: "2026-12-23T13:03:09.385905+00:00"
---

# echan

## 出来ること

- READMEによると、Claude Code、Codex、agy、dsh、kyoten向けに透明な常時最前面のLive2Dアバターを表示する。空白部分のクリック透過、口形同期、台詞表示、作業への反応を備える。音声とアバターは個別に切り替え可能。Claude CodeとCodexの許可要求に反応するが、agyには承認フックがない。

## 目的・背景

- コーディングエージェントの応答や作業状態をデスクトップで音声と表情により把握するためのツール。通信にはユーザー専用Unixソケットまたは認証付きWindows名前付きパイプを使用するとREADMEは説明している。

## 依存関係

- Node.js 24以降、pnpm 12。音声にはspeech.cppとDrama-3-JapaneseまたはIrodori-TTSの重みが必要。アバターなしで音声を使う場合はffplayも必要。

## 実行条件

- macOSまたはWindows 11。Linuxは未テスト。E-chanモデルの利用条件は個人の非商用ローカル利用限定。

対応言語: 不明（確認資料に明記なし）。
日本語対応: ローカル音声はDrama-3-JapaneseまたはIrodori-TTSの重みによる日本語音声。（出典: https://github.com/shino369/echan）

## 最短手順

- README記載の手順。Node.jsとpnpmを準備して以下を実行する。音声が不要ならvoice installを省略できる。
```bash
git clone https://github.com/shino369/echan.git && cd echan
pnpm install
node cli/echan.js fetch
node cli/echan.js voice install
node cli/echan.js setup
node cli/echan.js avatar on
node cli/echan.js install
```
音声を有効にする場合は `node cli/echan.js voice on` を実行する。

## 変更履歴

- 2026-12-23: 初回登録
