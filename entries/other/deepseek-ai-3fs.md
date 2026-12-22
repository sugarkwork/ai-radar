---
name: "Fire-Flyer File System (3FS)"
genre: "other"
url: "https://github.com/deepseek-ai/3FS"
flags: ["unverified"]
risk_notes: "元投稿の内部安全モデル、保証金、API Key制限、思考連鎖暗号化に関する主張は、添付READMEでは確認できない。3FSの機能としては掲載しない。READMEはvnextブランチと明記しており、mainとの差分に消去符号と専用KVCacheクライアントがある。性能値は作者の運用環境での報告で、独立実測は未確認。"
repo: "deepseek-ai/3FS"
stars: 11310
forks: 1244
open_issues: 219
size_kb: 16470
language: "C++"
created: "2025-02-27"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NFT_Chen/status/2134793185109119373"]
fetched_at: "2026-12-21T09:37:10.815671+00:00"
---

# Fire-Flyer File System (3FS)

## 出来ること

- READMEによると、SSDとRDMAネットワークを利用した共有ストレージを提供する。FUSE、USRBIO、ネイティブファイルシステム・Blobクライアントを備え、学習データのランダムアクセス、並列チェックポイント保存、推論用KVCacheに対応する。

## 目的・背景

- 分散AI学習・推論のストレージアクセスを支える。CRAQによる強整合性と、計算ノードからのストレージ配置を意識しないアクセスを設計上の特徴としている。

## 依存関係

- Ubuntu 24.04のDockerビルド環境を推奨。ネイティブビルドにはClang/LLVM 18、CMake 3.25以上、NinjaまたはMake、Meson、Rust 1.89以上などが必要。Boost 1.83.0やFoundationDBクライアントなどは構成時に取得される。

## 実行条件

- 対象ホストはx86_64のSSE4.2・AVX2、またはARM64のARMv8-A・LSEが必要。READMEではテスト付き8並列ビルドの目安をRAM 32 GiB、空きディスク60 GiBとしている。コンテナでビルドしたバイナリをホストで直接動かす場合は互換性のあるglibcとシステムライブラリが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、リポジトリを取得したディレクトリでサブモジュールを初期化する。
```bash
git submodule update --init --recursive
```
Docker環境を構築して起動する。
```bash
docker build -f docker/Dockerfile.build-env -t 3fs-build-env:dev docker
docker run --rm -it -v "$PWD":/workspace -w /workspace 3fs-build-env:dev bash
```
コンテナ内で構成・ビルドする。
```bash
jobs=8
cmake -S . -B build -DCMAKE_CXX_COMPILER=clang++-18 -DCMAKE_C_COMPILER=clang-18 -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DHF3FS_DEPENDENCY_BUILD_JOBS="$jobs" -DHF3FS_SHUFFLE_METHOD=g++10
cmake --build build -j "$jobs"
```
メモリ不足時はjobsを4に減らして同じbuildディレクトリで再実行する。これはビルド手順であり、クラスタの構築完了を示すものではない。

## 変更履歴

- 2026-12-22: 初回登録
