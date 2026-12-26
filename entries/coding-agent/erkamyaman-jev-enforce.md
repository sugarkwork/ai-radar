---
name: "jev-enforce"
genre: "coding-agent"
url: "https://github.com/erkamyaman/jev-enforce"
repo: "erkamyaman/jev-enforce"
license: "MIT"
stars: 30
language: "TypeScript"
created: "2026-09-21"
updated: "2026-12-25"
forks: 3
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 10
size_kb: 923
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、返信・編集・ルールの内容はTypeSafe APIへ送信される。ベンチマークは59例・19ルールに基づく作者報告であり、実運用での性能は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/TiagerBao/status/2132685095354134677"]
fetched_at: "2026-12-26T11:25:28.337446+00:00"
---

# jev-enforce

## 出来ること

- Claude Codeの最終返信とEdit、Write、MultiEditによるファイル編集を、プロジェクトのCLAUDE.mdまたはAGENTS.mdなどのルールに照らしてチェックする。違反を検出すると該当ルールを引用してClaudeに修正を促す。CLIで返信やコードをチェックでき、変更ファイルのルール確認をCIに組み込める。

## 目的・背景

- 作者は、CLAUDE.mdがコンテキストとして提示されても出力がルールに違反することがあり、出力後に確認する仕組みとして本ツールを説明している。READMEのベンチマークは19ルール・59例で、デフォルト閾値0.7ではprecision 93.3%、recall 93.3%と報告されている。これは作者による限定的な評価であり、一般的な精度を示す独立検証ではない。

## 依存関係

- Node.js 18以上とnpxでCLIを実行できる。Claude Codeプラグインとして使う場合はClaude Codeのプラグイン機構を利用する。チェックにはTypeSafeのJev APIキー（TYPESAFE_API_KEY）が必要で、返信・編集・ルールが同APIへ送信される。

## 実行条件

- APIキーを環境変数または ~/.claude/settings.json の env に設定する。キーがない場合はチェックされない。既定のJEV_ENFORCE_MODEはturnで、endにすると編集をターン終了時にまとめて確認する。JEV_ENFORCE_THRESHOLDの既定値は0.7、JEV_ENFORCE_OFF=1で無効化できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIは `npx jev-enforce check --as code src/orders.ts` または `npx jev-enforce check --as reply message.txt` で実行する。Claude Codeプラグインとして使う場合は `claude plugin marketplace add erkamyaman/jev-enforce`、続けて `claude plugin install jev-enforce@jev-enforce` を実行し、TYPESAFE_API_KEYを設定する。

## 変更履歴

- 2026-12-26: 初回登録
