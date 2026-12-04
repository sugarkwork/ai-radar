---
name: "Filament"
genre: "other"
url: "https://github.com/google/filament"
repo: "google/filament"
license: "Apache-2.0"
stars: 20820
language: "C++"
created: "2018-08-03"
updated: "2026-11-30"
forks: 2325
open_issues: 202
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1218192
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/flxrnc/status/2120237588594217105"]
fetched_at: "2026-11-30T07:42:29.603924+00:00"
---

# Filament

## 出来ること

- Filamentはリアルタイム物理ベースレンダリングエンジンです。READMEには、クラスタードフォワードレンダラー、物理ベースのライティングやマテリアル、影、スクリーンスペース反射・屈折、ポストプロセス処理などが挙げられています。glTF 2.0の読み込み機能も記載されており、対応するプリミティブ、アニメーション、拡張機能の一覧があります。

## 目的・背景

- READMEでは、可能な限り小さく効率的にすること、特にAndroidでの効率を重視して設計したと説明されています。

## 依存関係

- AndroidではMaven CentralからFilamentのライブラリを追加できます。README記載の例では`filament-utils-android`は`gltfio-android`に依存し、`gltfio-android`は`filament-android`に依存します。iOSではCocoaPodsの導入例があります。

## 実行条件

- READMEに記載された対象はAndroid、iOS、Linux、macOS、Windows、WASMです。グラフィックスAPIは対象環境ごとに異なり、OpenGL、OpenGL ES、Metal、Vulkan、WebGPU、WebGL 2.0が挙げられています。実際に利用できるAPIは環境に応じて選択してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 安定版の配布物はGitHub Releasesから入手できます。AndroidのREADME記載例は、`mavenCentral()`をリポジトリに加え、依存関係に`implementation 'com.google.android.filament:filament-android:1.81.0'`を指定する方法です。iOSでは`pod 'Filament', '~> 1.81.0'`の例があります。リリースアーカイブのホスト側ツールはランタイムライブラリと同じリリースのものを使うようREADMEが案内しており、特に`matc`で重要としています。

## 変更履歴

- 2026-12-04: 初回登録
