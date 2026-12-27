---
name: "Klippain"
genre: "other"
url: "https://github.com/Frix-x/klippain"
repo: "Frix-x/klippain"
license: "GPL-3.0"
stars: 1213
language: "Shell"
created: "2021-04-14"
updated: "2026-12-27"
forks: 278
open_issues: 10
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 17498
archived: false
flags: ["unverified"]
risk_notes: "対応機種についてREADMEは動作報告として記載しており、独立した実機検証は確認していない。詳細な機能説明・設定手順はREADMEからリンクされた別資料にあるが、今回は確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131398371755864536"]
fetched_at: "2026-12-27T16:37:20.723829+00:00"
---

# Klippain

## 出来ること

- READMEは、適応型ベッドメッシュ、プリンター用キャリブレーション、自動Input Shaperワークフロー、振動測定用マクロとスクリプトを機能として挙げている。

## 目的・背景

- Cartesian、CoreXY、CoreXZなど複数の構成で使える、モジュール式でカスタマイズ可能なKlipper設定を提供する。READMEにはVoron各機種、VZbot、Ender、Prusaなどでの動作報告が記載されている。

## 依存関係

- 導入前にKlipper、Moonraker、WebUIが必要。

## 実行条件

- READMEの導入手順はプリンターへのSSH接続を使い、インストールスクリプトを実行して設定を配置する。対象プリンターに合わせた設定とカスタマイズも必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Klipper、Moonraker、WebUIを用意し、SSHからREADME記載のインストールスクリプトを実行する。その後、構成ガイドに従ってプリンター設定を行う。自動更新を維持するため、Klippain本体のファイルを直接変更せず、overrideを使うようREADMEは案内している。

## 変更履歴

- 2026-12-27: 初回登録
