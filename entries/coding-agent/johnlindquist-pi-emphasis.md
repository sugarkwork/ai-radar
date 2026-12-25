---
name: "Pi Emphasis"
genre: "coding-agent"
url: "https://github.com/johnlindquist/pi-emphasis"
repo: "johnlindquist/pi-emphasis"
license: "MIT"
stars: 297
language: "TypeScript"
created: "2026-11-15"
updated: "2026-11-16"
forks: 19
open_issues: 10
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 309
archived: false
flags: ["unverified"]
risk_notes: "投稿の「零成本」は利用料金が発生しない意味とは限らない。READMEでは返信スタイル指示がプロンプトに約1,500トークン追加されると説明されており、モデル利用時の料金への影響は利用するモデルや料金条件による。READMEの動作確認はmacOSのみ。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2123672739886100489"]
fetched_at: "2026-12-25T16:34:00.567451+00:00"
---

# Pi Emphasis

## 出来ること

- Piのターミナル表示で、`[[Done]]`、`[[Failed]]`、`[[Needs you]]`などのラベルを色付きのアイコン付きピルとして描画し、見出しや行頭ラベル、太字、矢印、ツリー線にも装飾を加える。保存メッセージ、コピーしたテキスト、HTMLエクスポートは元のMarkdownのまま。Piのターミナル実行では、返信スタイルの指示をシステムプロンプトに追加する。

## 目的・背景

- Piの返信を視認しやすくし、状態や注意点、作業種別などを色とアイコンで区別する拡張。READMEのデモ返信は架空の例と明記されている。

## 依存関係

- Pi 1.5以降、`git`、色を表示できるターミナルが必要。アイコンと丸いピル端にはNerd Font記号を描画できるターミナルが必要。

## 実行条件

- READMEでの確認環境はmacOSのみ。Nerd Font記号が使えない場合は `PI_EMPHASIS_PILL_ICONS=0` と `PI_EMPHASIS_ROUND_CAPS=0` でアイコンと丸い端を無効化できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pi install git:github.com/johnlindquist/pi-emphasis` を実行し、Piで `/reload` を実行するかPiを再起動する。

## 変更履歴

- 2026-12-25: 初回登録
