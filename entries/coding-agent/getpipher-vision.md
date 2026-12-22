---
name: "@getpipher/vision"
genre: "coding-agent"
url: "https://github.com/getpipher/vision"
flags: ["unverified"]
risk_notes: "unverified。実用・再現性は未確認。機能と効果はREADMEの説明に基づく。画像の外部送信先は設定したモデル提供元に依存する。"
repo: "getpipher/vision"
stars: 17
forks: 13
open_issues: 12
size_kb: 148
language: "TypeScript"
created: "2026-07-09"
updated: "2026-09-02"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134544417801273831"]
fetched_at: "2026-12-21T07:41:06.834091+00:00"
---

# @getpipher/vision

## 出来ること

- 主モデルの画像入力対応に応じて画像を直接添付するか、設定した画像モデルに説明を委任する。画像パスのマーカー表示、貼り付け時のプレビュー、委任結果のキャッシュ、再試行、フォールバックを提供するとREADMEは説明する。

## 目的・背景

- 画像対応モデルでも別モデルへの委任が発生する問題を避けるため、主モデルの入力能力に応じて委任を切り替える設計。テキスト専用モデルでは画像モデルの設定が必要。

## 依存関係

- Pi coding agentを使用する。委任用のプロバイダーとモデルは ~/.pi/agent/models.json に定義し、モデルの input に text と image を指定する。

## 実行条件

- 実画像のターミナル表示には Kitty、Ghostty、WezTerm、Warp の単独起動または iTerm2 が必要。tmux や VSCode 等ではテキスト表示にフォールバックする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既存の pi-vision-tool と pi-paster を使用している場合は、それぞれ `pi uninstall npm:pi-vision-tool` と `pi uninstall npm:pi-paster` で削除する。`pi install npm:@getpipher/vision` で導入し、Pi 内で `/vision` を開く。テキスト専用モデルを使う場合は設定済みの画像モデルを選択する。

## 変更履歴

- 2026-12-22: 初回登録
