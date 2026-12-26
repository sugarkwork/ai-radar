---
name: "JevRouter"
genre: "agent-framework"
url: "https://github.com/BillionsBobby/JevRouter"
repo: "BillionsBobby/JevRouter"
license: "MIT"
stars: 477
language: "TypeScript"
created: "2026-09-18"
updated: "2026-11-29"
forks: 33
open_issues: 14
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 11
size_kb: 2878
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク値はREADME記載の実験結果で、独立実測ではありません。READMEでは公式Jev APIまたはOpenRouterのAPIキーを利用すると説明されていますが、料金や各サービスの利用条件はここでは確認していません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2132512439119880495"]
fetched_at: "2026-12-26T14:53:37.333800+00:00"
---

# JevRouter

## 出来ること

- モデル、サブエージェント、Skills、MCPツール、CLI、プラグインを候補集合にまとめ、Jevに型付きの選択を問い合わせます。ルーターは可用性、権限、リスク、確認条件を適用します。単一判断の`route`と複数ステップ計画の`plan`を提供し、判断・計画の記録を保存します。README記載のToolathlon比較は最初の5件のツール呼び出し予測を対象にしており、タスク完了率の測定ではありません。

## 目的・背景

- READMEでは、次にどの機能を使うかという選択を高速な判断モデルに任せ、推論モデルを実行・フォールバック層として維持する設計と説明しています。既定では判断のみで、暗黙の実行はありません。中・高・重大リスクの機能には確認を要求すると記載されています。

## 依存関係

- Node.js 20以上。Jev公式APIまたはOpenRouterを使う場合は対応するAPIキーが必要です。ラベル付きのdemo providerはキーなしでオフライン利用できるとREADMEに記載されています。

## 実行条件

- READMEのQuickstartは`npx --yes github:BillionsBobby/JevRouter agent start --agent codex`を示し、Claude Codeでは`--agent claude`、Cursorでは`--agent cursor`を指定しています。ルート単体の例ではOpenRouter APIキーを環境変数に設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20以上を用意し、`npx --yes github:BillionsBobby/JevRouter agent start --agent codex`を実行します。対話プロンプトで`typesafe`または`openrouter`を選び、対応するキーを入力します。キーなしで試す場合は、README記載のdemo providerを指定します。

## 変更履歴

- 2026-12-26: 初回登録
