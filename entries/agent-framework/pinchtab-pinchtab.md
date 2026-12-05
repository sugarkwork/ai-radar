---
name: "PinchTab"
genre: "agent-framework"
url: "https://github.com/pinchtab/pinchtab"
repo: "pinchtab/pinchtab"
license: "MIT"
stars: 10607
language: "Go"
created: "2026-02-15"
updated: "2026-11-24"
forks: 788
open_issues: 21
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 39876
archived: false
flags: ["unverified"]
risk_notes: "非ローカル環境での運用は、トークン、ネットワーク境界、TLS、公開するエンドポイントの保護が必要とREADMEに記載。公開インターネットへの直接公開は推奨されていない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119788095264665942"]
fetched_at: "2026-11-25T07:22:17.151934+00:00"
---

# PinchTab

> 出典の確認日時: 2026-11-25 07:21 UTC ～ 2026-11-25 07:22 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEでは、AIエージェントからChromeを操作するHTTP APIとCLI、ページの移動・構造化コンテンツ抽出・DOM操作、複数Chromeインスタンスの管理、サイト監査（スクリーンショット、コンソールエラー、壊れたアセット、アクセシビリティ、Core Web Vitals、セキュリティ所見）、サイト間の視覚比較を案内している。ヘッドレスと画面表示ありのChromeプロファイルに対応すると記載。

## 目的・背景

- ChromeをAIエージェントから直接操作する、単体で動くHTTPサーバーとして説明されている。READMEは、ローカルでの単一ユーザー利用を基本とし、非ローカルや分散構成を運用者が管理する高度な構成としている。

## 依存関係

- Go 1.26+と、ローカルにインストールしたChromeまたはChromiumがREADMEに記載されている。Dockerでの実行も選択肢として案内されている。

## 実行条件

- README記載の主な利用方法は、インストールスクリプトまたは`pinchtab daemon install`で導入して既定のヘッドレスChromeを起動する方法と、`pinchtab server`でサーバーを直接起動する方法。Windows利用者向けにも`pinchtab server`または`pinchtab bridge`が案内されている。既定のbindは127.0.0.1。ローカルサイト限定のブラウジング制限が有効で、公開サイトへのアクセスには明示的な許可が必要とREADMEにある。非ローカル公開時は認証トークン、ネットワーク境界、TLS等を運用者が保護する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: `pinchtab daemon install`でデーモンを導入・起動し、エージェントまたは手動のAPI呼び出しから利用する。サーバーを直接起動する場合は`pinchtab server`。サイト監査の例は`pinchtab audit https://example.com --output-dir ./audit`。

## 変更履歴

- 2026-12-05: 初回登録
