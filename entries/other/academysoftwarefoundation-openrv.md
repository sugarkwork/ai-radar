---
name: "Open RV"
genre: "other"
url: "https://github.com/AcademySoftwareFoundation/OpenRV"
repo: "AcademySoftwareFoundation/OpenRV"
license: "unknown"
stars: 800
language: "C++"
created: "2022-10-31"
updated: "2026-11-27"
forks: 262
open_issues: 136
commits_30d: 34
commit_cadence: "daily"
commits_90d: 85
size_kb: 30494
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub APIでunknown。READMEはmacOS Ventura 13以降、Windows 10以降、Rocky Linux 8/9を対応OSとしている。他の現行Linux系統は時間が確保できる場合の対応としている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/flxrnc/status/2120237588594217105"]
fetched_at: "2026-11-30T07:45:24.702347+00:00"
---

# Open RV

## 出来ること

- VFX・アニメーション向けの画像・シーケンスビューア。READMEは高性能、ハードウェアアクセラレーション、パイプライン向けであると説明している。

## 目的・背景

- VFX・アニメーションアーティスト向けの画像・シーケンス閲覧ソフトウェア。

## 依存関係

- ソース取得時はサブモジュールを含めるため `git clone --recursive` を使用する。ビルドにはOS別パッケージ・依存関係の準備が必要で、詳細は公式ビルド文書を参照。

## 実行条件

- README記載の対応環境はmacOS Ventura 13以降、Windows 10以降、Rocky Linux 8/9。CentOS 7は2025年時点でサポート終了。他の現行OS（主に他のLinux系統）は時間が確保できる場合の対応としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースを取得する場合は `git clone --recursive https://github.com/AcademySoftwareFoundation/OpenRV.git`。ビルドする場合は先にOS別セットアップを行い、その後共通ビルド手順に進む。

## 変更履歴

- 2026-12-04: 初回登録
