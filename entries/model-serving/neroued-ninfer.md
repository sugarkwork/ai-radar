---
name: "NInfer"
genre: "model-serving"
url: "https://github.com/Neroued/ninfer"
repo: "Neroued/ninfer"
license: "Apache-2.0"
stars: 3735
language: "C++"
created: "2026-06-26"
updated: "2026-12-30"
forks: 881
open_issues: 125
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 56319
archived: false
flags: ["unverified"]
risk_notes: "X投稿が報告するColab G4上の性能値、512Kコンテキスト、9.78MトークンのKVキャッシュ容量、Colab CLI経由のエージェント運用は、添付READMEでは確認できない。README記載のGPUターゲットはRTX 5090とDGX Sparkで、Colab G4（RTX PRO 6000 Blackwell）の対応はREADMEから確認できない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ethan11O1/status/2130089978336260120"]
fetched_at: "2027-01-02T11:40:56.150455+00:00"
---

# NInfer

## 出来ること

- NInferはC++製のLLM推論エンジン。単一GPUからマルチノード、分離型Prefill/Decode構成までのサービングを掲げ、OpenAIおよびAnthropic互換APIを提供する。README記載のGPUターゲットはNVIDIA RTX 5090とDGX Spark。対応モデル群にQwen4-35B-A3Bが含まれ、DFlash/DFlash2も記載されている。

## 目的・背景

- ハードウェア効率とシステム境界を重視し、HTTPサービング、要求スケジューリング、コンテキストメモリ管理、分散処理、GPU実行をネイティブC++コードベースにまとめる設計。モデルを自己完結型.ninfer成果物へ変換し、起動時に構成と物理メモリ予算を検証する方針を説明している。

## 依存関係

- READMEのQuick StartではLinux、CMake 3.25以上、Ninja、C++20コンパイラ、標準的なシステム開発パッケージを要件としている。モデル変換には別途Python変換依存関係のインストール手順がある。

## 実行条件

- READMEに記載のGPUビルド対象はRTX 5090（x86_64）またはDGX Spark/GB10（aarch64）。CPU専用ビルドはLinuxのx86_64/aarch64に対応し、GPUツールキット不要とされる。Colab G4/RTX PRO 6000 Blackwellでの実行対応はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux上でGPUターゲットを選び、CMake presetで構成・ビルドする。Python変換依存関係を導入し、組み込みレシピを一覧してチェックポイントを.ninfer形式へ変換する。examples/configsから設定例をコピーし、ninfer-serve --dry-runで検証してから起動する。READMEにはOpenAI互換エンドポイントへのcurl例もある。

## 変更履歴

- 2027-01-02: 初回登録
