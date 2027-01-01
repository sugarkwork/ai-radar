---
name: "OpenShellMenu"
genre: "other"
url: "https://github.com/pandaJS404/OpenShellMenu"
repo: "pandaJS404/OpenShellMenu"
license: "MIT"
stars: 99
language: "Rust"
created: "2026-12-21"
updated: "2026-12-25"
forks: 0
open_issues: 2
commits_30d: 20
commit_cadence: "daily"
commits_90d: 20
size_kb: 1747
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/fhwofjow51260/status/2138996161830879372"]
fetched_at: "2027-01-01T22:13:23.456146+00:00"
---

# OpenShellMenu

## 出来ること

- Windows 11のデスクトップ、フォルダー、ファイル、画像などの右クリックメニューを場面別に確認・管理できます。「新規作成」や「プログラムから開く」の項目にも対応し、変更前の差分確認、バックアップ、回 rollbackがREADMEに記載されています。共有CLSIDの項目は複数場面に影響する場合があり、「表示更多选项」の一部AppX項目は非表示にできない制約があります。

## 目的・背景

- Windows 11のネイティブメニューを保ちながら、不要な項目をGUIで管理するツールとして説明されています。READMEによると、Shell APIでメニューを読み取り、変更はWindowsの登録機構を通じて行います。

## 依存関係

- READMEに記載された構成はRustとGPUI（`=0.3.0`）。操作にはWindows Shell APIおよびレジストリ機構を使います。

## 実行条件

- README記載の対象はWindows 11 x64です。配布版はポータブルZIPまたはセットアップEXEとして案内され、ポータブル版は`OpenShellMenu.exe`と`osm-probe.exe`を同じディレクトリに置いて通常ユーザー権限で起動する手順です。ローカルビルドにはRustツールチェーン（rustupとMSVC Build Tools）が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、Releasesからポータブル版を取得して展開し、`OpenShellMenu.exe`と`osm-probe.exe`を同じディレクトリに置いて通常ユーザー権限で起動します。対象のメニュー場面を選び、項目を確認して変更内容を適用します。READMEは変更前の差分プレビュー、バックアップ、回滚機能を説明しています。

## 変更履歴

- 2027-01-01: 初回登録
