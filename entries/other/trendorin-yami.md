---
name: "yami"
genre: "other"
url: "https://github.com/Trendorin/yami"
repo: "Trendorin/yami"
license: "MIT"
stars: 564
language: "Rust"
created: "2026-11-03"
updated: "2026-12-27"
forks: 28
open_issues: 5
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 74332
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2125024098388463844"]
fetched_at: "2026-12-27T19:26:32.751728+00:00"
---

# yami

## 出来ること

- READMEでは、Waylandコンポジター向けのデスクトップシェルとして、バー、ランチャー、ドック、通知、ロック画面、ウィジェット、設定画面を提供すると説明されています。ファイルマネージャー、画像ビューアー、プレーヤー、スクリーンショット機能などは個別モジュールとして利用できます。スクリーンショットには注釈、8言語の文字認識、QRコード認識があり、バーにはマイク・カメラ・画面共有の使用状況を示すプライバシー表示があります。

## 目的・背景

- 暗色とアクセントカラー、ピクセルフォントを使ったデスクトップ環境を提供するプロジェクトです。READMEは、シェルをRustで実装し、ツールキットを使わずソフトウェア描画すると説明しています。

## 依存関係

- READMEに明記された機能別の外部依存には、文字認識用のtesseract、QRコード認識用のzbarimg、デバイス管理用のudisks2、指紋認証用のfprintd、画面切り抜き用の任意のONNXモデルがあります。機能や環境によって必要なものが異なります。

## 実行条件

- Linux上のWayland環境が対象です。READMEではniri、Hyprland、sway、その他のwlrootsコンポジターへの対応を説明しています。Rust 1.89以上の表記もあります。README記載のインストール例は `bash <(curl -fsSL https://raw.githubusercontent.com/Trendorin/yami/main/install.sh)` です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順例: `bash <(curl -fsSL https://raw.githubusercontent.com/Trendorin/yami/main/install.sh)`。インストール時の処理やオプションはREADMEのInstallation節を参照してください。

## 変更履歴

- 2026-12-27: 初回登録
