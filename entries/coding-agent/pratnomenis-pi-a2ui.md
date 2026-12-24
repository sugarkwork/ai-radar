---
name: "pi-a2ui"
genre: "coding-agent"
url: "https://github.com/Pratnomenis/pi-a2ui"
repo: "Pratnomenis/pi-a2ui"
license: "Apache-2.0"
stars: 2
language: "TypeScript"
created: "2026-12-11"
updated: "2026-12-18"
forks: 0
open_issues: 5
commits_30d: 23
commit_cadence: "daily"
commits_90d: 23
size_kb: 724
archived: false
flags: ["unverified"]
risk_notes: "READMEはフォームにパスワードやAPIキーを入力しないよう案内しており、Piがツールの入力と結果を履歴に保持する場合があると説明している。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2133819573686145429"]
fetched_at: "2026-12-24T13:30:13.438533+00:00"
---

# pi-a2ui

## 出来ること

- Piのターミナル内で、関連する質問をまとめたフォームを表示し、回答を次の処理に渡せる。READMEではNode.jsのバージョン、OS、テストランナーを選んでCIワークフロー作成前に指定する例を挙げている。フォームのほか、表示を維持するウィジェットと読み取り専用ビューアーも提供する。

## 目的・背景

- Piのコーディング作業中に、エージェントが必要な選択をターミナル上のフォームで確認し、回答を後続ステップで使えるようにする。

## 依存関係

- README記載の導入条件はNode.js 22.19以降。テスト済みのPiバージョンは1.9.1。

## 実行条件

- 対話フォームにはPiのterminal modeが必要。print、JSON、RPC modeではテキストプレビューを返す。画像、アイコン、動画、音声はテキスト表示となり、日付と時刻のフィールドは入力値を受け付ける。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.19以降で `pi install npm:@pratnomenis/pi-a2ui@0.1.0` を実行し、Piを起動するかセッション内で `/reload` を実行する。`/pi-a2ui status` で有効状態と `tui` モードを確認する。モデルなしで試す場合は `/a2ui-demo configuration` を実行し、項目を編集してSubmitを選ぶ。

## 変更履歴

- 2026-12-24: 初回登録
