---
name: "jev-harness"
genre: "agent-framework"
url: "https://github.com/AntonioCoppe/jev-harness"
flags: ["unverified"]
risk_notes: "READMEの速度比較は作者の環境での測定。24行のフィルタリングでClaude Code CLIが48.9秒、Jevと本ライブラリが1.3秒と報告されている。一般的な速度改善は未確認。信頼度ゲートの有効性はバックエンドの信頼度校正に依存する。"
repo: "AntonioCoppe/jev-harness"
stars: 15
forks: 3
open_issues: 0
size_kb: 8130
language: "TypeScript"
created: "2026-09-18"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133555451505648075"]
fetched_at: "2026-12-25T04:24:49.623110+00:00"
---

# jev-harness

## 出来ること

- choice・score・noulの回答をポリシーでアクションに変換する。信頼度が低い場合はレビューなどへ回し、シャドーモードでは実際の副作用を起こさず予定アクションを記録する。レシピと評価CLIでアクションを検査できる。

## 目的・背景

- 構造化された状態を持つアプリで、通知、キュー投入、抑制などの判断を運用に組み込むためのライブラリ。会話履歴の圧縮機能は対象外。TypeSafeとは非提携。

## 依存関係

- Node.js 20以上とjev-harness npmパッケージ。TypeSafe Jev APIを呼ぶ場合はTypeSafe APIキーが必要。DecisionBackendを実装すればローカルモデルやルールも利用できる。

## 実行条件

- TYPESAFE_API_KEYを設定してJev APIを利用する。自前のバックエンドはDecisionBackendのsystemOneを実装する。自己ホストの互換サーバーにはTYPESAFE_BASE_URLを設定する。OSの明示的な対応範囲はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20以上で npm install jev-harness を実行し、TYPESAFE_API_KEYを設定する。DecisionHarnessを生成し、runにstate、questions、policyを渡す。副作用を避ける場合はmodeをshadowにする。付属リポジトリの評価は npm run eval -- eval/fixtures/alert-gate.jsonl で実行する。

## 変更履歴

- 2026-12-25: 初回登録
