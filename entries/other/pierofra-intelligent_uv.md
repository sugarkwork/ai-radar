---
name: "Intelligent UV Mapping"
genre: "other"
url: "https://github.com/PieroFra/intelligent_uv"
flags: ["unverified"]
risk_notes: "README記載のテスト結果や性能例は作者による報告で、独立した動作確認・実測ではありません。"
repo: "PieroFra/intelligent_uv"
stars: 4
forks: 0
open_issues: 0
size_kb: 34288
language: "Python"
created: "2026-10-23"
updated: "2026-12-24"
archived: false
license: "GPL-3.0"
commits_30d: 28
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/nagi_aiwatch/status/2132426613593956739"]
fetched_at: "2026-12-26T17:35:53.338900+00:00"
---

# Intelligent UV Mapping

## 出来ること

- BlenderでUVのシーム計画、アンラップ、パッキング、品質レポートをまとめて実行するアドオン。READMEでは、曲率に基づくシーム、UVアイランドの統合、テクセル密度の調整、UDIM複数タイル、非破壊プレビューを説明しています。任意でRizomUVとの連携もあります。これらはREADMEに記載された機能です。

## 目的・背景

- UV展開の工程を一括化し、手作業のシームや既存UVを保護しながら結果を確認できるようにすることを目的としたツールです。機能説明および結果例はリポジトリ作者の記述です。

## 依存関係

- Blenderのみで使うネイティブ版と、任意のRizomUV連携を含むフル版があります。READMEによると、RizomUVの自動連携機能はWindows限定で、手動の書き出し・読み込みは全プラットフォームで利用可能です。

## 実行条件

- README記載の対象はBlender 4.2 LTS以降、推奨版はBlender 5.2 LTSです。ネイティブ版はBlender Extensions向け、フル版はGitHub Releasesから配布されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubのv1.2.2 Releaseからフル版ZIPまたはネイティブ版ZIPを取得し、BlenderのPreferencesで「Install from Disk...」を選択してインストールします。アドオンを有効にした後、3D ViewportのSidebar（Nキー）から「Intelligent UV」を開きます。上書き再インストール時は、アクティブなインストールを置き換える前にBlenderを再起動するようREADMEに記載されています。

## 変更履歴

- 2026-12-26: 初回登録
