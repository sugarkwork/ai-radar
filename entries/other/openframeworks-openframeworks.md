---
name: "openFrameworks"
genre: "other"
url: "https://github.com/openframeworks/openFrameworks"
flags: ["unverified"]
risk_notes: "ライセンスは取得済みメタデータで不明。添付READMEにライセンス条件の明記はない。投稿のOpus 5.5との連携についてもREADMEに記載はない。 GitHub APIでライセンスを確認できていません。"
repo: "openframeworks/openFrameworks"
stars: 10483
forks: 2567
open_issues: 1040
size_kb: 2216299
language: "C++"
created: "2009-10-21"
updated: "2026-12-24"
archived: false
license: "unknown"
commits_30d: 4
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/0xclayo/status/2123361962536890594"]
fetched_at: "2026-12-25T02:15:06.274840+00:00"
---

# openFrameworks

## 出来ること

- C++でクリエイティブコーディングを行うためのツールキット。READMEではコア、追加機能を提供するaddons、使用例を示すexamplesを案内している。

## 目的・背景

- openFrameworksはプロジェクトとライブラリを所定のディレクトリ構成で管理する。安定版と開発中のmasterが区別され、異なるリリースの混用は避けるよう案内されている。

## 依存関係

- GitHubリポジトリには外部依存関係が含まれないとREADMEは説明している。各プラットフォームのscripts内にあるdownload_libs.shで取得する。プロジェクトジェネレーターのサブモジュールも初期化が必要。

## 実行条件

- READMEのビルド表にはWindows MSYS2、Windows Visual Studio、Linux 64 & Arm、Emscripten、macOS、iOS & tvOSが掲載されている。GitHub版には各サンプルのプロジェクトファイルがないため、project generatorで生成する。プロジェクトを移動すると相対パスが壊れる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 手軽に始める場合はREADMEから対象OSのリリースとセットアップガイドを開く。GitHub版を使う場合は対象プラットフォームのdownload_libs.shで依存関係を取得し、リポジトリ内でgit submodule init、git submodule updateを実行する。project generatorのAdvanced Optionsを有効にし、Update Multipleでexamples/を指定してプロジェクトファイルを生成する。

## 変更履歴

- 2026-12-25: 初回登録
