---
name: "Tripo 3D Blender Plugin"
genre: "3d-motion"
url: "https://github.com/Tripo-Developer/tripo-3d-for-blender"
repo: "Tripo-Developer/tripo-3d-for-blender"
license: "MIT"
stars: 94
language: "Python"
created: "2025-04-10"
updated: "2025-11-06"
forks: 30
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2359
archived: false
flags: ["unverified"]
risk_notes: "生成結果の品質・実用性は独立検証していない。APIキーの取得とインターネット接続が必要。APIの料金・利用上限はREADMEに記載がない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/flxrnc/status/2135027601240478079"]
fetched_at: "2026-12-22T06:28:41.481561+00:00"
---

# Tripo 3D Blender Plugin

## 出来ること

- Tripoの3D生成機能をBlenderに統合し、テキスト、単一画像、複数視点画像から3Dモデルを生成するとREADMEは説明している。生成の進捗を表示する機能も記載されている。

## 目的・背景

- Tripoの3D生成機能をBlender内で利用するためのプラグイン。

## 依存関係

- Blender 3.0以降、インターネット接続、Tripo APIキーが必要。

## 実行条件

- APIキーはTripo Platformで取得し、プラグインパネルに入力してConfirmで検証する。料金や利用上限はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ZIPをダウンロードし、Blenderの Edit > Preferences > Add-ons > Install から選択してインストールし、「Tripo_3D」アドオンを有効化する。パネルにAPIキーを入力してConfirmを押す。テキスト生成ではプロンプトとモデル版を指定し、必要なら設定後Generateを押す。画像生成では単一画像または複数視点モードを選び、画像を読み込んで設定後Generateを押す。

## 変更履歴

- 2026-12-22: 初回登録
