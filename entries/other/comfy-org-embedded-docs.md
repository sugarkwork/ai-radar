---
name: "Comfy-Org/embedded-docs"
genre: "other"
url: "https://github.com/Comfy-Org/embedded-docs"
repo: "Comfy-Org/embedded-docs"
stars: 71
forks: 42
open_issues: 6
size_kb: 75437
language: "Python"
created: "2025-05-24"
updated: "2026-12-28"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/mapte_fireball/status/2138424196451704917"]
fetched_at: "2026-12-31T20:04:58.789216+00:00"
---

# Comfy-Org/embedded-docs

## 出来ること

- ComfyUIのcore node向けドキュメントを管理し、ComfyUI内で変更をプレビューし、Comfy docs用のMDXとナビゲーションに同期する手順がREADMEに記載されています。

## 目的・背景

- ノードごとのドキュメントをロケール別に管理し、英語版を原文として他言語版を生成する構成です。READMEでは、埋め込みcustom nodeの文書は別の案内先を参照するよう区別しています。

## 依存関係

- 翻訳・文書生成パイプラインはAPI quotaを使用するとREADMEに記載されています。プレビュー手順にはComfyUIと、このリポジトリのeditable installが示されています。

## 実行条件

- プレビューはComfyUIを起動してfrontend tabを更新する手順です。docs同期では必要に応じてComfyUIとComfy docsのリポジトリパスを環境変数で指定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ドキュメント変更をプレビューする場合、READMEの手順に従い任意でeditable installし、ComfyUIを起動してfrontend tabを更新します。docsへの同期は、repo rootから対象docsのパスを指定してsyncスクリプトを実行する手順が記載されています。

## 変更履歴

- 2026-12-31: 初回登録
