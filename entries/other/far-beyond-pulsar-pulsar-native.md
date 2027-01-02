---
name: "Pulsar Native"
genre: "other"
url: "https://github.com/Far-Beyond-Pulsar/Pulsar-Native"
repo: "Far-Beyond-Pulsar/Pulsar-Native"
license: "MPL-2.0"
stars: 467
language: "Rust"
created: "2025-09-15"
updated: "2027-01-02"
forks: 47
open_issues: 175
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 310328
archived: false
flags: ["unverified"]
risk_notes: "READMEは早期開発の実験的なエンジンで、本番ゲームにはまだ推奨しないと説明しています。Linux x64、macOS（Apple Silicon）、Android ARM64はPreviewで、エンドツーエンドの動作確認は未完了とされています。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2126549145984893420"]
fetched_at: "2027-01-02T06:07:00.125932+00:00"
---

# Pulsar Native

## 出来ること

- Rust製の実験的なゲームエンジン。Blueprints、TypeScript、Rustを同じプロジェクトで使えるとREADMEは説明しています。Voxelの惑星・月・小惑星や、掘削・建築可能なワールドの例があり、Helio GPU renderer、マルチプレイヤー機能も紹介されています。

## 目的・背景

- スケーラビリティ、モジュール性、現代的なシステム設計を重視するゲームエンジンとして開発されています。エディター、レンダラー、スクリプト、物理が同じ型付きコンポーネントを扱い、機能をプラグインとして構成する設計をREADMEが説明しています。

## 依存関係

- ソースビルドにはGit、rustup、justが必要です。プラグイン、Helio renderer、一部依存関係はGit submoduleで、READMEは`git clone --recursive`での取得を案内しています。WindowsはVisual Studio C++ build toolsとPowerShell 7、LinuxはUbuntu 24.04向けのシステムパッケージ、macOSはXcode command line toolsを案内しています。

## 実行条件

- READMEでSupportedとされるゲームのビルド・実行先はWindows x64です。Linux x64、macOS（Apple Silicon）、Android ARM64はPreview、iOS・Meta Quest・WebなどはExperimentalです。利用可能なビルドはReleasesページで確認する形式です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Git、rustup、justなどREADME記載のツールを用意します。2. `git clone --recursive https://github.com/Far-Beyond-Pulsar/Pulsar-Native.git`で取得し、リポジトリに移動します。3. エディターをプラグイン込みでビルドする場合は`just plugins`を実行し、Windowsでは`target\release\pulsar_engine.exe --project-path assets/examples/voxel_planet`を起動します。Linux・macOSの実行ファイル名は`target/release/pulsar_engine`です。

## 変更履歴

- 2027-01-02: 初回登録
