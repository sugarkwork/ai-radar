---
name: "tsgateway"
genre: "coding-agent"
url: "https://github.com/LORE-AILabs/tsgateway"
repo: "LORE-AILabs/tsgateway"
license: "MIT"
stars: 4
language: "Go"
created: "2026-12-28"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 430
archived: false
flags: ["unverified"]
risk_notes: "READMEの主張に基づく紹介であり、記載されたセキュリティ設計や動作は独立検証していない。/manageは設定により起動時自動有効化が可能で、既定OFFという説明にはこの例外がある。Go 1.27.4以降がビルド要件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/LOREbeginning/status/2138409815005102161"]
fetched_at: "2026-12-31T11:51:40.923398+00:00"
---

# tsgateway

## 出来ること

- Windows PC上で動くトレイ常駐型の単一exeゲートウェイ。READMEによると、Tailscale Serve経由で`/shell`（PowerShell実行・ファイル転送）、`/manage`（管理操作）、`/system`（情報取得・再起動）を提供する。ゲートごとのトークン権限、ローカル管理Web UI、監査ログを備え、`/shell`は専用の標準WindowsユーザーとJob Objectで隔離し、実行transcriptを記録できない場合は実行を止める設計と説明されている。

## 目的・背景

- 外部から自宅Windows PCの操作・管理を行う際に、直接シェルログインではなく機能別APIと個別の許可を使うためのゲートウェイ。READMEでは、iPhoneからの直接承認経路をAI側の経路と分け、Panic OFFでゲートを閉じ保留申請を破棄できる設計としている。これらは作者の設計説明であり、独立した安全性評価ではない。

## 依存関係

- READMEに明記されたビルド要件はGo 1.27.4以降。接続構成にはTailscale Serveを使い、README記載の転送先は`127.0.0.1:18789`。

## 実行条件

- Windows PC向け。ビルド済みの`tsgateway.exe`を起動して利用する。READMEはWindows上でのビルド手順と、Linux/macOSからWindows用exeをクロスビルドする手順も記載している。Tailscale Serveと接続側の設定が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのセットアップ手順に従い、`tsgateway.exe`をリポジトリルートまたは`config/gateway.json`を置いたフォルダから起動する。初回はローカル管理画面からトークンを発行・設定し、必要なゲートをローカル管理または承認フローで有効にする。v0.9.2以前から更新する場合は、自己再起動経由でexeを差し替えず、ローカルで停止してから差し替える。更新後に`gateway policy changed or incomplete`で起動が止まった場合は、READMEの手順で設定と許可ポリシーを照合してから確認記録を行う。

## 変更履歴

- 2026-12-31: 初回登録
