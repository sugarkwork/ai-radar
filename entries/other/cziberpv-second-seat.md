---
name: "second-seat"
genre: "other"
url: "https://github.com/cziberpv/second-seat"
repo: "cziberpv/second-seat"
license: "MIT"
stars: 301
language: "C#"
created: "2026-12-26"
updated: "2027-01-01"
forks: 16
open_issues: 2
commits_30d: 47
commit_cadence: "daily"
commits_90d: 47
size_kb: 4914
archived: false
flags: ["unverified"]
risk_notes: "README記載の実機結果は作者による2026年12月の測定で、独立検証ではない。Windows 11のビルド差、複数モニター構成、Bluetooth機器、他社ハードウェアでの再現性には制約がある。カーネルアンチチートは未テスト。未署名バイナリに対するDefender検知の報告あり。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RoundtableSpace/status/2138843909501682115"]
fetched_at: "2027-01-01T13:14:53.326790+00:00"
---

# second-seat

## 出来ること

- Windows 11 PC上で、最大2人がそれぞれのモニター、キーボード、マウス、音声出力、Windowsアカウントを使うための構成を提供する。READMEによると、子セッションへのログインと入力にはローカルRDPを使い、映像はDesktop Duplicationと共有GPUテクスチャ、音声はWASAPI loopbackとnamed pipeで扱う。2つのWoW Foreverクライアントを同じRTX 3080 Tiで動かした作者測定では、2席目の2560×1440で中央値87 fps、5% low 59 fpsだった。

## 目的・背景

- 作者は自宅で1台のPCを使って2人でWoWを遊ぶ目的で開発したと説明している。READMEでは、Windowsのchild sessionを利用し、既存のWindows機能をつなぐ約2,700行のコードとして紹介されている。

## 依存関係

- Windows 11が必要。README記載の実装はWindows child sessions、FreeRDP、WindowsのUmPass入力ドライバー、Desktop Duplication、共有GPUテクスチャ、WASAPI、named pipeを利用する。インストーラーで導入可能。

## 実行条件

- 最大2席。子セッションを使う2席目のWindowsアカウントにはパスワードが必要。作者はWindows 11 ProおよびHomeの特定ビルドで試し、別ユーザーでのサインイン可否にビルド差があったと報告している。ゲームがリモートセッションを検出する場合があり、カーネルアンチチートは未テスト。Bluetoothは実機未試験で、USB接続または専用USBレシーバーを推奨。ゲームパッドは未対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: ReleasesからSecondSeatSetup.exeをダウンロードして実行し、セットアップ画面で2席目の機器とモニターを割り当て、Windowsアカウントを選択または作成してInstallを押す。インストール後、トレイアイコンからOpenを選ぶ。バイナリは未署名で、Windowsが発行元不明の警告を表示する。

## 変更履歴

- 2027-01-01: 初回登録
