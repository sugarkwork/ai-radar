---
name: "ha-bambulab"
genre: "other"
url: "https://github.com/greghesp/ha-bambulab"
repo: "greghesp/ha-bambulab"
stars: 2570
forks: 322
open_issues: 13
size_kb: 51963
language: "Python"
created: "2023-01-13"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hsianghui/status/2136012186317422740"]
fetched_at: "2026-12-24T20:37:30.497976+00:00"
---

# ha-bambulab

## 出来ること

- Bambu Labプリンターの印刷状態、進捗、温度、ファン、AMS・外部スプール、カメラ、印刷操作、HMSエラーなどをHome Assistantへ連携する。READMEにはダッシュボードカードや自動化用機能も記載されている。モデルにより利用できるエンティティは異なる。

## 目的・背景

- Bambu Labプリンターの状態をHome Assistantで扱い、センサー情報の表示や印刷操作、自動化に利用するための連携。

## 依存関係

- Home Assistantのカスタムインテグレーション。プリンターのMQTT状態配信を購読する。Bambu Cloud接続ではアカウントのメールアドレスとパスワードまたはメール認証コードを利用し、LAN Modeではプリンターのシリアル番号、IPアドレス、アクセスコードを利用する。

## 実行条件

- README記載の対応機種はA、P、X、Hシリーズの各モデル。利用可能なエンティティは機種により異なる。Bambu Cloud接続またはLAN接続を選択でき、LAN Modeはインターネット接続なしでも利用可能と記載されている。最低Home AssistantバージョンはREADMEのバッジが参照するhacs.jsonに依存するため、ここでは値を記載しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstallationおよびConfiguration手順に従ってHome Assistantへインストールし、プリンターを追加する。Bambu Cloud接続ではアカウント認証情報等、LAN Modeではシリアル番号・IPアドレス・アクセスコードを設定する。

## 変更履歴

- 2026-12-24: 初回登録
