---
name: "Pectin"
genre: "other"
url: "https://github.com/Cosmo/pectin"
flags: ["unverified"]
risk_notes: "READMEの結果はmacOS 27.2.1（26B131）が対象。Wi-Fiとカメラは以前のビルドでの実演。Metalアプリの互換性は部分的で、HDMI音声にも制限がある。投稿のXcode実行とSwiftからのGPIO直接制御は添付READMEでは確認できない。準備処理は対象ドライブ全体を消去する。"
repo: "Cosmo/pectin"
stars: 1744
forks: 107
open_issues: 10
size_kb: 3746
language: "C"
created: "2026-12-16"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/FumiShingai/status/2135861058170761468"]
fetched_at: "2026-12-25T04:44:07.698249+00:00"
---

# Pectin

## 出来ること

- 作者によるとPi 5、Compute Module 5、Pi 500+でmacOSを直接起動できる。Pi 5ではGPIOの入出力・割り込み、GPU描画、デュアルディスプレイなどを報告。Metalの描画・計算はPi 5とCM5で部分対応。最大120fps、Pi 5のPCIe HAT経由NVMe読み取り500 MB/s超は作者の報告値。Apple Pay、FairPlay保護メディア、Neural Engineは利用できないとされる。

## 目的・背景

- Raspberry Pi上でmacOSデスクトップを利用するためのプロジェクト。専用ドライブから起動し、取り外して元の環境に戻す構成。

## 依存関係

- 対応Raspberry Pi、Apple silicon Mac、32 GB以上の予備USBドライブ・NVMe SSD・SDカードのいずれかが必要。READMEによるとNVMeコントローラーは4 KiBメモリページ対応が必要。

## 実行条件

- 作者のテスト構成はPi 5 8 GB、CM5 4 GB（CM5 IO Board）、Pi 500+ 16 GB。UART0、I²C1、SPI0は開発継続中。Secure Enclaveを必要とする機能は動作しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応機材と予備ドライブを用意し、tools/prepare/README.mdを読む。Apple silicon Macで ./pectin-prepare を実行する。対象ドライブは全消去される。インストーラーがAppleからmacOSを取得し、検査して書き込む。ドライブをPiに接続して電源を入れる。初回起動には約15分かかる場合がある。

## 変更履歴

- 2026-12-25: 初回登録
