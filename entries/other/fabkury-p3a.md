---
name: "p3a — Pixel Art Player"
genre: "other"
url: "https://github.com/fabkury/p3a"
repo: "fabkury/p3a"
license: "Apache-2.0"
stars: 106
language: "C"
created: "2025-11-06"
updated: "2026-12-18"
forks: 7
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 6
size_kb: 731776
archived: false
flags: ["unverified"]
risk_notes: "README内で利用に必要なAPIキーの取得条件や各外部サービスの利用条件は確認できない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2126511144903065798"]
fetched_at: "2027-01-02T03:24:06.458988+00:00"
---

# p3a — Pixel Art Player

## 出来ること

- READMEによると、ESP32-P4搭載の4インチ画面でMakapix Club、Giphy、Klipy、複数の美術館のIIIFコレクション、ローカルファイルを表示し、自動で切り替えられる。アニメーションWebP・GIF・APNGと静止画PNG・JPEG・BMPに対応すると記載。タッチ操作、ブラウザーのWeb UI、REST APIから再生や設定を操作できる。

## 目的・背景

- READMEでは、開発ボードを机上などで使う常時稼働のアートフレームにするプロジェクトとして説明されている。

## 依存関係

- READMEのQuick Startに記載された構成品はWaveshare ESP32-P4-WIFI6-Touch-LCD-4B、microSDカード（最低4 GB、推奨16 GB以上）、USB-Cデータケーブル、USB電源、小型ドライバー。GiphyまたはKlipyのトレンドGIF利用には各APIキーが必要と記載。

## 実行条件

- README記載の初期設定では、microSDカードを装着し、USB接続したコンピューターからWeb Flasherでファームウェアを書き込み、初回起動時にp3a-setup Wi-Fiへ接続してWi-Fiを設定する。ローカルファイルはUSBまたはWi-Fiで転送でき、USB経由ではmicroSDへファイルをコピーできる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Start: microSDカードを装着し、p3a Web Flasherでファームウェアを書き込む。初回起動時にp3a-setupネットワークへ接続してWi-Fiを設定する。その後、対応サービスのAPIキーを設定するか、Makapix Clubに登録して送信するか、USBでローカルファイルをコピーする。

## 変更履歴

- 2027-01-02: 初回登録
