---
name: "Aman Check"
genre: "other"
url: "https://github.com/MidZai/aman_check"
repo: "MidZai/aman_check"
license: "MIT"
stars: 117
language: "Swift"
created: "2026-10-12"
updated: "2026-12-24"
forks: 10
open_issues: 9
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 100
size_kb: 10008
archived: false
flags: ["unverified"]
risk_notes: "READMEの記述に基づく候補情報です。測定値やガイド付きテストの正確性・再現性は独立に確認していません。READMEではmacOS 13以降、Apple SiliconおよびIntel対応とされています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/fhwofjow51260/status/2136436219852824882"]
fetched_at: "2026-12-26T02:49:30.137594+00:00"
---

# Aman Check

## 出来ること

- 中古Macのロック状態、バッテリー、内蔵SSD、構成、センサー情報を自動確認し、画面・キーボード・トラックパッド・スピーカー・カメラ・ポートなどのガイド付きテスト結果を記録します。PDFとJSONの状態レポート、診断ログを出力できます。READMEは、レポートを認証や保証ではなく、日付時点の自己診断として説明しています。

## 目的・背景

- 個人間で中古Macを売買するときに、測定できる値と利用者が実施したテストを整理し、技術に詳しくない人にも読める状態レポートを作ることを目的としています。

## 依存関係

- READMEによるとSwift Package Managerを使用し、Xcodeプロジェクトは不要です。ビルドにはCommand Line Toolsで足りると記載されています。

## 実行条件

- README記載の対応条件はmacOS 13 Ventura以降、Apple SiliconおよびIntel Macです。アプリは未署名のため、初回起動時にmacOSのセキュリティ設定で許可する手順が案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubの最新リリースからDMGを取得し、Aman CheckをApplicationsフォルダへ移動して起動します。初回起動をmacOSに止められた場合は、READMEの案内に従ってプライバシーとセキュリティ設定から「Open Anyway」を選ぶか、macOS 13/14ではアプリをControlクリックして「開く」を選びます。チェック項目を実行し、結果をPDFまたはJSONで保存します。

## 変更履歴

- 2026-12-26: 初回登録
