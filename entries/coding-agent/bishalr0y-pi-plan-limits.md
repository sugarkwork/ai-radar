---
name: "pi-plan-limits"
genre: "coding-agent"
url: "https://github.com/bishalr0y/pi-plan-limits"
repo: "bishalr0y/pi-plan-limits"
license: "MIT"
stars: 4
language: "TypeScript"
created: "2026-12-05"
updated: "2026-12-15"
forks: 1
open_issues: 0
commits_30d: 32
commit_cadence: "daily"
commits_90d: 32
size_kb: 5730
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はトークン使用量を各社サブスクリプション等の利用と合わせて表示するように述べているが、READMEではトークン集計はPiセッションのみで、Claude・Codex・Cursorアプリの利用は含まれないと明記されている。 利用状況エンドポイントは非公開仕様で、READMEも変更の可能性を記載。トークン集計はPiのセッションファイルのみが対象で、Claude・Codex・Cursorアプリでの利用は含まれない。費用はPiが記録したAPI価格による推定で、サブスクリプション請求額ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2133094996874027482"]
fetched_at: "2026-12-26T07:02:06.157845+00:00"
---

# pi-plan-limits

## 出来ること

- Piのフッターにアクティブなプロバイダーの利用状況を表示し、`/plan-limits`でログイン済みプロバイダーのプラン名、利用枠、リセット時刻を確認できる。利用率70%で黄色、90%で赤色になり、90%と100%到達時に通知する。対応アダプターとしてClaude、Codex、Cursor、CopilotがREADMEに記載されている。Piのセッションファイルを集計し、今日・7日・30日・90日のトークン数、推定費用、キャッシュヒット率、呼び出し数などを`/usage`で表示する。

## 目的・背景

- Pi上で各プロバイダーの利用枠やリセット時刻を確認し、Piセッションのトークン使用量を集計するための拡張機能。READMEによると利用枠の数値は各プロバイダーの利用状況エンドポイントから取得する。これらのエンドポイントは非公開仕様で変更される可能性がある。

## 依存関係

- Pi拡張機能として導入する。READMEはnpm経由またはGitHub経由の`pi install`コマンドを案内している。プロバイダーごとのアダプターは、Piに該当プロバイダーが登録されている場合に有効になる。

## 実行条件

- 利用にはPiと、対象プロバイダーに対応したログイン情報または資格情報が必要。READMEにはClaude、Codex、Cursor、Copilotごとの資格情報の取得元が記載されている。利用状況はプロバイダー別のリクエスト間隔やエラー時のバックオフに従って取得される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、`pi install npm:pi-plan-limits`または`pi install git:github.com/bishalr0y/pi-plan-limits`を実行する。Piで利用するプロバイダーにログインし、フッターまたは`/plan-limits`で利用枠を確認する。トークン集計は`/usage`で表示できる。

## 変更履歴

- 2026-12-26: 初回登録
