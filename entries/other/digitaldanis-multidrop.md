---
name: "MultiDrop"
genre: "other"
url: "https://github.com/digitaldanis/multidrop"
repo: "digitaldanis/multidrop"
license: "GPL-3.0"
flags: ["unverified"]
risk_notes: "READMEではWindows版AirDropを0.3の新機能とし、iPhoneを使った動作確認はまだ行っていないと記載。AirDropは対応Wi-Fiカードと別途導入する無線プログラムが必要で、README記載の対応範囲や機能が個々の環境で動作するかは未確認。"
stars: 42
forks: 8
open_issues: 3
size_kb: 6852
language: "Python"
created: "2026-10-13"
updated: "2026-12-31"
archived: false
commits_30d: 64
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/awe0_io/status/2129890089480450306"]
fetched_at: "2027-01-02T10:59:24.203854+00:00"
---

# MultiDrop

## 出来ること

- READMEによると、Windows・Linux上でQuick Share/Nearby Share、AirDrop、LocalSendによるファイル送受信、ブラウザー経由の受信、AirPlay画面ミラーリング・音声再生を提供する。AirDropは対応Wi-Fiカードと別プログラムが必要。WindowsのミラーリングはMultiDrop-Setup.exeが必要で、portable版には含まれない。

## 目的・背景

- READMEは、iPhone、Android、Samsungなど異なる端末の共有方式を一つのPCアプリで扱い、ローカルネットワーク上でファイルを送受信する目的を説明している。クラウド、ケーブル、アカウントを使わないという説明はプロジェクト作者による記載。

## 依存関係

- README記載では、Linuxの他ディストリビューション向け導入にPython 3.11以上、GTK 4、libadwaitaが必要。AirDropはLinuxでOwly、Windowsでnekodropの無線機能を別途導入する。

## 実行条件

- README記載の配布・対応環境はWindows 10/11、Ubuntu 24.04以降、Debian 13以降。Fedora、Arch、openSUSEなどではソースを取得してデスクトップ用インストーラーを実行する手順が案内されている。AirDropは対応Wi-Fiカードが必要。個々の環境での動作は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsはREADMEのReleasesからMultiDrop-Setup.exeを取得して実行し、案内に従ってローカルネットワーク用のファイアウォール許可を設定する。Ubuntu/DebianはREADME掲載のリポジトリ登録手順後にaptでインストールするか、Releasesのdebパッケージをインストールする。受信は端末から送信し、送信はMultiDropウィンドウへファイルをドロップするか、端末を選んでファイルを指定する。

## 変更履歴

- 2027-01-02: 初回登録
