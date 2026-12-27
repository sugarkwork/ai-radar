---
name: "CFPilot"
genre: "other"
url: "https://github.com/xmwengxing/CFPilot"
repo: "xmwengxing/CFPilot"
license: "AGPL-3.0"
stars: 3403
language: "Go"
created: "2026-10-21"
updated: "2026-12-26"
forks: 970
open_issues: 87
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 25251
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるVLESS・Trojan・XHTTP対応は、確認できたREADME本文では裏付けられなかったため未確認。READMEではコントロール面はPages固定、データ面はPagesまたはWorkersと説明され、Workers利用時は独自ドメインが必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2132091452314325329"]
fetched_at: "2026-12-26T23:54:07.512529+00:00"
---

# CFPilot

## 出来ること

- READMEによると、Cloudflare Pages上のコントロール面と、PagesまたはWorkers上のデータ面を分けて配置し、プロキシ運用や優選サブスクリプション管理を行う。CLI、デスクトップ版、Docker版が案内されている。投稿に記載されたVLESS・Trojan・XHTTP対応は、確認できたREADME本文では確認できない。

## 目的・背景

- READMEは、プロキシカーネル、優選サブスクリプション、ローカル接続優選、盲中継・クラウド監視、異地ネットワークをまとめる構成として説明している。優選時の挙動や効果はREADME上の説明であり、独立した実測結果ではない。

## 依存関係

- CLIはNode.js 18以上が必要。デスクトップ版はLinuxでCGO_ENABLED=0の静的ビルドと説明され、Node.jsやGTKは不要。LinuxのGUI表示ではWebKitGTKを使い、利用できない場合はシステムブラウザーへフォールバックする。Docker版はDockerで実行する。

## 実行条件

- 全自動デプロイにはCloudflare API Tokenが必要で、データ面をWorkersにする場合はREADME記載の追加権限が必要。コントロール面はPages固定、データ面はPagesまたはWorkers。Workers利用時は独自ドメインが必要で、workers.devへの直アクセスはできないとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCLI手順は `npx -y cfpilot@latest deploy`。案内に従ってアカウントを検出し、KVを作成または再利用してデータ面・コントロール面を配置する。Node.js 18以上が必要。READMEは全自動化にCloudflare API Tokenが必要とし、Tokenを保存する場合の注意点も案内している。

## 変更履歴

- 2026-12-27: 初回登録
