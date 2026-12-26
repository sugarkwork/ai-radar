---
name: "lease-please"
genre: "coding-agent"
url: "https://github.com/andykog/lease-please"
repo: "andykog/lease-please"
license: "MIT"
stars: 33
language: "TypeScript"
created: "2026-12-25"
updated: "2026-12-26"
forks: 10
open_issues: 1
commits_30d: 35
commit_cadence: "daily"
commits_90d: 35
size_kb: 445
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/yttySs/status/2136855990595449092"]
fetched_at: "2026-12-26T19:18:36.468148+00:00"
---

# lease-please

## 出来ること

- エージェントがポート、デスクトップアプリ、サインイン済みブラウザプロファイル、画面などの共有資源を使う前にリースを取得し、他のセッションが解放を待てる。リースはエージェント停止時に終了する。READMEは、これは合意による調整であり、リースを使わない人やエージェントの利用をブロックするロックではないと説明している。

## 目的・背景

- 同じマシン上の複数エージェントがポートやアプリなどを同時に使って衝突するのを避けるため、共有資源の利用順を調整する。

## 依存関係

- READMEに明示的な依存パッケージの一覧はない。導入方法としてPi、Claude Code、Codex、OpenCode 2向けのコマンドを掲載している。

## 実行条件

- READMEによるとmacOS、Linux、Windowsに対応し、リースは1台のマシン上の1ユーザー向け。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codexでは `codex plugin marketplace add andykog/lease-please` の後に `codex plugin add lease-please@andykog` を実行する。READMEは、ターン終了時にリースを解放するため、Codexから求められたときにフックを信頼する設定を推奨している。ポート3000を利用する例では、エージェントが `lease_acquire({ name: "port:3000", description: "dev server for the checkout page" })` で取得してからサーバーを起動する。

## 変更履歴

- 2026-12-26: 初回登録
