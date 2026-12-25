---
name: "pi-lull"
genre: "coding-agent"
url: "https://github.com/ajsait/pi-lull"
repo: "ajsait/pi-lull"
stars: 1
forks: 0
open_issues: 0
size_kb: 53
language: "TypeScript"
created: "2026-12-15"
updated: "2026-12-16"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2133457292523721176"]
fetched_at: "2026-12-25T06:42:17.396612+00:00"
---

# pi-lull

## 出来ること

- 作者のREADMEによると、Piのツール呼び出しを1行にまとめ、連続する3件以上の成功を折りたたむ。失敗時は終了コードとエラー末尾3行を表示する。クリックやCtrl+Oで詳細を展開できる。思考ブロックの表示切り替えや、作業中の庭・振り子・木のアニメーションも備える。作者は、モデルに渡る結果や保存済みセッションは変更しないと説明している。プライバシー保護や機密情報の除去を目的とした機能ではない。

## 目的・背景

- Piの会話本文を読みやすく保ちながら、長いツール出力や思考ブロックの表示量を抑えるための拡張。READMEによると、Piの描画メソッドをラップして表示を調整し、元のメソッドをプロセスごとに保存する。

## 依存関係

- READMEの要件はPi 1.10.0。任意のテストキットにはpython3が必要。作者によると、テスト初回実行時にpyteが~/.cache/pi-lull-tests/へインストールされる。Pi Calmやpi-hushを使用中の場合は、同じ箇所を変更するため先に削除するよう案内されている。

## 実行条件

- 作者がテストしたPiの版は1.10.0。公開APIがない描画部分をラップするため、Piの更新で互換性が失われる可能性がある。READMEでは、対象メソッドがなくなった場合は該当部分のみ無効化すると説明している。クリック操作には既定のfullscreenモードが必要。通常モードではCtrl+Oまたは/lull offを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Piで `pi install git:github.com/ajsait/pi-lull` を実行する。
2. Piを再起動するか `/reload` を実行する。
3. `/lull` または `/lull on` で有効化する。
4. ツールの詳細はクリックまたはCtrl+Oで表示する。`/lull off` で元の表示に戻す。

## 変更履歴

- 2026-12-25: 初回登録
