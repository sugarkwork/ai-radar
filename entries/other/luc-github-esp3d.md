---
name: "ESP3D 3.1"
genre: "other"
url: "https://github.com/luc-github/ESP3D"
repo: "luc-github/ESP3D"
license: "GPL-3.0"
stars: 2015
language: "C"
created: "2015-04-16"
updated: "2026-12-01"
forks: 503
open_issues: 7
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 18
size_kb: 141833
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120451466670321711"]
fetched_at: "2026-12-02T09:16:07.374419+00:00"
---

# ESP3D 3.1

## 出来ること

- READMEでは、ESP8266/ESP8285およびESP32（original、pico、S2、S3、C3、C6）向けに、3Dプリンター、サンドテーブル、CNCで使用するファームウェアと説明されている。

## 目的・背景

- 対象機器に合わせた設定とWebUIパッケージの選択が必要。READMEは設定作成にConfiguratorを利用できると案内している。

## 依存関係

- READMEはESP3D-WEBUI v3.1と、システムおよびシステムファームウェアに応じたWebUIパッケージを使用すると説明している。

## 実行条件

- README記載の対応対象はESP8266/ESP8285とESP32（original、pico、S2、S3、C3、C6）。コンパイル前にconfiguration.hを用途に合わせて編集する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対象システムに合わせてconfiguration.hを編集するか、ESP3D-Configuratorで生成する。2. 対象のシステムとファームウェアに合うESP3D-WEBUIパッケージを選ぶ。3. インストール手順はREADMEが案内する公式ドキュメントを参照する。

## 変更履歴

- 2026-12-04: 初回登録
