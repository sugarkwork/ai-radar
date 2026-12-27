---
name: "pi-anthropic-auth"
genre: "coding-agent"
url: "https://github.com/gotgenes/pi-anthropic-auth"
repo: "gotgenes/pi-anthropic-auth"
license: "MIT"
stars: 460
language: "TypeScript"
created: "2026-04-22"
updated: "2026-12-26"
forks: 40
open_issues: 0
commits_30d: 32
commit_cadence: "daily"
commits_90d: 100
size_kb: 1811
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131282914423808094"]
fetched_at: "2026-12-27T20:16:09.444943+00:00"
---

# pi-anthropic-auth

## 出来ること

- PiでClaude Pro/MaxのOAuthログインを使う際、Anthropicへのリクエストを互換性向けに整形する拡張。READMEによると、OAuthアクセストークン（`sk-ant-oat`）を検出した場合に限り適用され、通常のAnthropic APIキーや他プロバイダーへのリクエストはそのまま通る。対話中のリクエストとコンパクションにも適用される。

## 目的・背景

- PiはAnthropic APIキーを標準で扱える一方、Claude Pro/MaxのOAuthサブスクリプション利用向けに互換性調整を加えるもの。README記載の機能説明であり、ここでは独立した実機検証をしていない。

## 依存関係

- Pi拡張として使う場合はPi 0.86.0以降が必要。Pi 0.80.8〜0.85.xには2.x系を使うとREADMEに記載。TypeScriptのソースを含むため、Pi外でパッケージのtransportを利用する場合はesbuild、Vite、Wrangler等のバンドラーが必要で、素のNode.jsではnode_modules内の`.ts`を読み込めない。

## 実行条件

- README記載の導入コマンドは `pi install npm:@gotgenes/pi-anthropic-auth`。導入後、Piで `/login anthropic` を実行してログインし、Claude Pro/Maxモデルを選ぶ。Pi外でtransportを使う場合は別途pi-aiとバンドラーが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:@gotgenes/pi-anthropic-auth` を実行する。
2. Piで `/login anthropic` を実行する。
3. Claude Pro/Maxモデルを選択して利用する。

## 変更履歴

- 2026-12-27: 初回登録
