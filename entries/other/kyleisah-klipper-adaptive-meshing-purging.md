---
name: "Klipper Adaptive Meshing & Purging (KAMP)"
genre: "other"
url: "https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging"
repo: "kyleisah/Klipper-Adaptive-Meshing-Purging"
license: "GPL-3.0"
stars: 2234
language: "unknown"
created: "2022-11-17"
updated: "2026-09-14"
forks: 209
open_issues: 21
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 14557
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2133276260885463311"]
fetched_at: "2026-12-25T17:49:08.693843+00:00"
---

# Klipper Adaptive Meshing & Purging (KAMP)

## 出来ること

- Klipperとプローブを使う3Dプリンター向けの設定パック。READMEでは、exclude_objectの情報を使い、印刷範囲に合わせてベッドメッシュを生成し、印刷範囲の近くにパージを配置する機能を説明している。

## 目的・背景

- 印刷に使う範囲だけをメッシュ化し、狭い範囲でより密なメッシュを利用できるようにすることを目的としている。READMEは、パラメーターをスライサーから渡さずexclude_objectの情報を使う設計も説明している。

## 依存関係

- Klipper、プローブ、printer.cfg内の[exclude_object]、moonraker.conf内の[file_manager] enable_object_processing: Trueが必要。スライサー側でオブジェクトをラベル付けする設定も必要とREADMEに記載されている。

## 実行条件

- Klipperデバイス上で設定する。プローブを使う適応型メッシュにはプローブが必要。KlickyやEuclidなど、プリントヘッドに統合されていないプローブでは、READMEの説明に従い接続・取り外し用マクロを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、KlipperデバイスへSSH接続し、公式リポジトリをcloneする。Configurationへのシンボリックリンクを作成してKAMP_Settings.cfgをコピーし、必要な機能の設定ファイルをincludeする。最後にprinter.cfgへ[include KAMP_Settings.cfg]を追加し、ファームウェアを再起動する。設定ファイルの場所は環境に合わせる。

## 変更履歴

- 2026-12-25: 初回登録
