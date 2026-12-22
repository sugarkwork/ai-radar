---
name: "Show Me What You Want (smyw)"
genre: "coding-agent"
url: "https://github.com/nishuzumi/show-me-you-want-skill"
repo: "nishuzumi/show-me-you-want-skill"
license: "MIT"
stars: 276
language: "JavaScript"
created: "2026-11-10"
updated: "2026-12-17"
forks: 31
open_issues: 1
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 22
size_kb: 46748
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2122291239454212200"]
fetched_at: "2026-12-22T05:04:37.985163+00:00"
---

# Show Me What You Want (smyw)

## 出来ること

- 公式READMEは、実行中ページを静的スナップショット化し、増分パッチと模擬データを重ねて変更案をレビューするツールとして説明しています。Before/After比較、画面上での要素編集や注釈、弹窗・ドロワーのプレビュー、Agentとのブラウザー内対話も案内されています。これらはREADMEに記載された作者側の機能説明です。

## 目的・背景

- READMEでは、業務コードを変更する前に実ページの見た目を保ったスナップショット上で変更案を確認し、フィードバックを反映してから正式なコード変更に進むワークフローとして説明されています。新規ページはplan.jsonでHTMLファイルを指定して作成できるとも記載されています。

## 依存関係

- READMEによると、静的サーバー、SSE、ファイル監視、CLIブリッジはNode.js標準ライブラリで実装され、npm installは不要です。スナップショット取得には本機のChromeまたはChromiumが必要です。

## 実行条件

- README記載の要件は、レビューサービスがNode.js 18以上、スナップショットコマンドがNode.js 22以上および本機のChrome/Chromiumです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の流れ: 1) 対象プロジェクトのローカル開発サービスを起動する。2) Agentに「先にsmywで案を見せて、直接コードを変更しないで」と依頼する。3) `node skills/smyw/scripts/snapshot.mjs <対象ページURL> .smyw/<feature>/app --wait '<セレクター>'` でページを静的スナップショット化する。4) `.smyw/<feature>/plan.json` とパッチを用意し、`node skills/smyw/scripts/serve.mjs .smyw/<feature>/plan.json --check` で検査後、`node skills/smyw/scripts/serve.mjs .smyw/<feature>/plan.json --open` でレビューサービスを起動する。5) フィードバックをパッチに反映して案を確認し、確認後に業務コードを変更する。これはREADME記載の手順です。

## 変更履歴

- 2026-12-22: 初回登録
