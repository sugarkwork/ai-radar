---
name: "KuKu Remote"
genre: "other"
url: "https://github.com/kukuvm/kuku-remote"
repo: "kukuvm/kuku-remote"
stars: 1651
forks: 195
open_issues: 2
size_kb: 55645
language: "Rust"
created: "2026-11-26"
updated: "2026-12-23"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/fhwofjow51260/status/2133900830223007900"]
fetched_at: "2026-12-23T11:23:43.210138+00:00"
---

# KuKu Remote

## 出来ること

- Rust製のリモートデスクトップ。READMEではE2E暗号化、最大144fpsの映像配信、Androidのroot不要操作、ファイル転送、クリップボード同期、画面一覧、無線サブディスプレイ、MCPゲートウェイを紹介している。対応機能は版とOSによって異なる。iOS/iPadOSは操作側として利用でき、共有側は画面共有に限定される。

## 目的・背景

- 複数の端末を遠隔操作し、デスクトップやヘッドレス環境の端末操作をまとめて扱うためのツール。LAN、P2P、セルフホストまたは公式リレーを利用できると作者は説明している。最大フレームレートや暗号化の実装、実用性能は独立検証していない。

## 依存関係

- フル版はTauri 2とReactを使用。Lite版はWebViewを必要としない。READMEではOSごとの画面取得・映像エンコード方式を説明している。ビルドに必要な依存パッケージの全一覧は添付範囲では確認できない。

## 実行条件

- フル版はWindows 10/11、macOS 12.3以降、Linux x64/ARM64。LiteはWindows 7 SP1–11、macOS 11以降、glibc 2.28以降のLinux。Androidは10以降のarm64-v8a、iOS/iPadOSは14以降。Web操作には現行のブラウザーを使用する。HarmonyOS NEXTはソースビルドのプレビュー版。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式GitHub Releasesから対象OS・版のインストーラーを選ぶ。接続先で9桁の端末ID、LAN IPまたはホスト名を確認し、操作側から入力する。5分間有効の動的セキュリティコードまたはカスタムパスワードで接続する。READMEでは同一アカウントの端末間の信頼接続も案内している。

## 変更履歴

- 2026-12-23: 初回登録
