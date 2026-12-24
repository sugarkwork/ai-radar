---
name: "Blood"
genre: "other"
url: "https://github.com/anomalyco/blood"
flags: ["unverified"]
risk_notes: "READMEによるとpre-alphaで、1.0以前は後方互換性がなく、所有権チェッカーには既知の抜けがある。暗号機能とTLSは未監査で本番利用しないよう記載されている。READMEにある機能・性能の説明は作者側の記述で、独立した実測ではない。"
repo: "anomalyco/blood"
stars: 8053
forks: 254
open_issues: 1596
size_kb: 105583
language: "C"
created: "2026-12-12"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hsianghui/status/2135811843822363022"]
fetched_at: "2026-12-24T07:46:33.743891+00:00"
---

# Blood

## 出来ること

- BloodはネイティブコードとWebAssemblyにコンパイルするシステムプログラミング言語。READMEは、ガベージコレクタなしのコンパイル時所有権検査、プロパティベーステスト、有限モデルのモデル検査、構造化並行処理、コンパイル時コード生成を説明している。リポジトリにはUI、SQL、HTTPなどのライブラリも含まれる。これらはREADMEに記された作者側の機能説明。

## 目的・背景

- READMEは「anything」の構築に使える高速な言語と紹介し、増分チェック、テストしやすさ、メモリ安全性、WebAssemblyサイズを特徴として挙げている。処理速度やサイズ比較は作者側の説明であり、ここでは独立実測として扱わない。

## 依存関係

- 対応プラットフォームごとに要件が異なる。macOS 15以降のApple SiliconではXcode Command Line Tools、Linux x86-64ではglibc 2.27以降・Clang 16以降・対応CPU、Linux arm64ではglibc 2.27以降・Clang 16以降・対応CPUが必要。WebAssemblyビルドにはwasm-ldが必要。Windows 10/11 x86-64は実験的対応。

## 実行条件

- README掲載のUIライブラリ要件は通常の言語要件と別で、macOSではXcode Command Line Tools 16.3以降、LinuxではClang 19以降、Vulkanドライバー、`wgpu-native` v29などが必要。詳細はリポジトリの各ガイドを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、インストールスクリプトを取得して実行し、`$HOME/.blood/bin`をPATHに追加した後、`blood new hello && cd hello`、`blood test`、`blood run`を実行する流れ。コーディングエージェント向けには「Set up Blood from https://github.com/anomalyco/blood and read its skill.」というプロンプトも掲載されている。

## 変更履歴

- 2026-12-24: 初回登録
