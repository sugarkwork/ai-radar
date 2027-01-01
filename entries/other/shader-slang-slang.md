---
name: "Slang"
genre: "other"
url: "https://github.com/shader-slang/slang"
repo: "shader-slang/slang"
license: "unknown"
stars: 5944
language: "C++"
created: "2017-06-09"
updated: "2027-01-01"
forks: 561
open_issues: 2413
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 286098
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIのライセンス情報はunknown。リポジトリのライセンス条件は確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/marfinxx/status/2138978667459993845"]
fetched_at: "2027-01-01T21:20:49.910077+00:00"
---

# Slang

## 出来ること

- Slangはシェーダー言語およびコンパイラで、D3D12、Vulkan、Metal、D3D11、CUDA、CPU向けのコード生成に対応するとREADMEに記載されている。モジュール、ジェネリクス、インターフェース、機能差を扱うcapability systemを備え、既存HLSLコードはそのまま、または小さな変更でコンパイルできるとしている。

## 目的・背景

- 大規模で高性能なシェーダーコードを、モジュール化しながら開発・保守しやすくすることを目的とする。READMEはNVIDIA、大学研究者らとの長年の協業を背景として挙げている。

## 依存関係

- READMEには利用時の必須依存関係の一覧は記載されていない。

## 実行条件

- READMEによると、コンパイラとライブラリはWindows、Linux、macOSでビルド可能で、各OSのx86_64とaarch64に対応。WebAssemblyはexperimental。配布バイナリにはslangc、コンパイラ共有ライブラリ、slang.hが含まれる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは、GitHub Releasesのビルド済みバイナリを使う方法を最短の導入方法として案内している。Vulkan SDKにもバージョン1.3.296.0以降で含まれる。コマンドライン利用は公式User's Guideのslangc説明を参照。

## 変更履歴

- 2027-01-01: 初回登録
