---
name: "MainsailOS"
genre: "other"
url: "https://github.com/mainsail-crew/MainsailOS"
repo: "mainsail-crew/MainsailOS"
license: "GPL-3.0"
stars: 761
language: "Shell"
created: "2020-08-02"
updated: "2026-11-28"
forks: 379
open_issues: 6
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 6
size_kb: 9678
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131636496306520352"]
fetched_at: "2026-12-27T11:42:21.724337+00:00"
---

# MainsailOS

## 出来ること

- Klipper、Moonraker、Mainsail、Crowsnest、Sonar、Nginxを含む、3DプリンターのSBC向け事前設定済みOSイメージを提供する。UARTは既定で有効。KlipperのInput Shaperに必要なPython依存関係と、Katapult経由のファームウェア書き込みに必要なpython3-serialも含む。Raspberry Pi用イメージはRaspberry Pi OSベース、その他のSBC用はArmbianまたはベンダーOSベースとREADMEに記載。

## 目的・背景

- KlipperとMainsailの導入開始を簡単にし、必要なソフトウェアをまとめた状態で使えるようにすることを目的とする。

## 依存関係

- イメージにはKlipper、Moonraker、Mainsail、Crowsnest、Sonar、Nginxが含まれる。Input Shaper用Python依存関係とKatapult用python3-serialも同梱される。

## 実行条件

- 3Dプリンターのシングルボードコンピューター向け。Raspberry PiではRaspberry Pi OS、その他のSBCではArmbianまたはベンダーOSをベースにしたイメージを提供するとREADMEに記載。対応ボードの網羅的な一覧や必要なハードウェア仕様は、このREADMEには記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既成イメージの導入手順は公式ドキュメント（https://docs-os.mainsail.xyz）を参照。独自イメージのビルドは、リポジトリをforkし、設定変更またはモジュール追加を行ってfork先へpushする。GitHub Actionsがpushごとにテスト用artifactをビルドし、正式リリース用イメージはReleaseアクションを手動実行して公開する。

## 変更履歴

- 2026-12-27: 初回登録
