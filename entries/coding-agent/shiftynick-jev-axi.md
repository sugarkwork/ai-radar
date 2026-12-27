---
name: "jev-axi"
genre: "coding-agent"
url: "https://github.com/shiftynick/jev-axi"
flags: ["unverified"]
risk_notes: "READMEにある判定結果、速度、料金、効果は作者の報告・例であり、独立実測ではない。Jevの料金や利用条件、APIキー取得条件は添付READMEだけでは確定できない。"
repo: "shiftynick/jev-axi"
stars: 50
forks: 12
open_issues: 6
size_kb: 605
language: "TypeScript"
created: "2026-09-16"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 13
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131381185901203889"]
fetched_at: "2026-12-27T18:04:15.853488+00:00"
---

# jev-axi

## 出来ること

- READMEでは、Jevに型付きの質問を送り確率で回答させるCLIとして説明されている。Claude CodeまたはCodexのBash実行前に判定するPreToolUseフック、シェル等で使うguard、取得テキスト内の指示検出のほか、ログの原因分析、diffレビュー、項目の分類・順位付けなどのコマンドを掲載。README中の判定例や速度・料金は作者提示の例で、独立検証済みの性能を示すものではない。

## 目的・背景

- コーディングエージェントのコマンド実行前や、エージェントが取得したテキストを扱う際に、Jevによる追加判定を挟む用途として紹介されている。READMEは、コード理解の代替にはならず、判断用途に使うよう説明している。

## 依存関係

- TypeSafeのJevを利用し、READMEの例ではTYPESAFE_API_KEYを設定する。グローバルnpmインストールまたはnpxでの実行例がある。

## 実行条件

- READMEには `npm install -g jev-axi` または `npx -y jev-axi` の導入例と、`TYPESAFE_API_KEY`、`.env.local`／`.env`、または `jev-axi config set apiKey` によるキー設定例がある。Claude CodeまたはCodexのPreToolUseフック設定例もある。OSや必要なNode.js/npmのバージョンは添付READMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従いnpmまたはnpxでCLIを用意し、JevのAPIキーを設定する。`jev-axi setup safety` でClaude CodeまたはCodex向けのPreToolUseフックを設定できるとREADMEに記載。入力例は `echo '{"tool_name":"Bash","tool_input":{"command":"pnpm test"}}' | jev-axi hook pre-tool-use --explain`。取得テキストの検査例は `jev-axi guard < issue-42.txt`。

## 変更履歴

- 2026-12-27: 初回登録
