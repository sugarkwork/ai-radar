---
name: "pi-ask-user"
genre: "coding-agent"
url: "https://github.com/edlsh/pi-ask-user"
repo: "edlsh/pi-ask-user"
license: "MIT"
stars: 209
language: "TypeScript"
created: "2026-02-16"
updated: "2026-12-25"
forks: 57
open_issues: 2
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 46
size_kb: 2290
archived: false
flags: ["unverified"]
risk_notes: "実機での動作や再現性は独立確認していない。添付READMEの範囲では依存関係と対応OSの明記を確認できない。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/GitTrend0x/status/2137443520239616190"]
fetched_at: "2026-12-29T01:59:00.827536+00:00"
---

# pi-ask-user

## 出来ること

- Piパッケージとして対話式の`ask_user`ツールを追加し、エージェント実行中にユーザーの判断を収集する。READMEでは、検索可能な単一選択、複数選択、自由記述、独立した2〜4問の一括提示と送信前レビュー、選択時の追加コンテキスト、タイムアウト、overlayまたはinline表示、対話UIが利用できない場合のフォールバックを説明している。機能説明は公式READMEに基づき、実機での動作は独立確認していない。

## 目的・背景

- エージェントの実行中に判断が必要な場面でユーザーに質問し、回答を受け取れるようにする。作者は高影響の設計判断や曖昧・競合する要件での意思決定支援を、同梱skillの用途として説明している。

## 依存関係

- 添付READMEの範囲では依存パッケージやバージョンの明記を確認できない。

## 実行条件

- READMEに記載された導入方法は`pi install npm:pi-ask-user`。設定ファイルは既定で`~/.pi/agent/ask-user.json`、または`PI_CODING_AGENT_DIR`指定時のagentディレクトリ内に置く。対応OSや必要なPiのバージョンは添付READMEの範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pi上で`pi install npm:pi-ask-user`を実行して導入する。ツール名は`ask_user`。単一の質問は`question`、複数の独立した質問は`questions`に指定する。表示方式は`displayMode`で`overlay`または`inline`を選べる。

## 変更履歴

- 2026-12-29: 初回登録
