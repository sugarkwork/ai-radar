---
name: "HRX System / Loom"
genre: "model-serving"
url: "https://github.com/ROCm/hrx-system"
repo: "ROCm/hrx-system"
license: "Apache-2.0"
stars: 227
language: "C"
created: "2026-03-27"
updated: "2026-12-16"
forks: 64
open_issues: 110
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 332089
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとtech previewで、インターフェースと対応ターゲットは変更中です。現行の対応ターゲットおよびインストール手順は公式ドキュメントで確認してください。実用性・再現性は未確認です。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/ai_hakase_/status/2121710769863557374"]
fetched_at: "2026-12-16T14:45:22.398311+00:00"
---

# HRX System / Loom

## 出来ること

- LoomはCPU、GPU、NPU向けネイティブプログラムの言語・コンパイラです。リポジトリにはコンパイラ、実行ライブラリ、ネイティブAMDデバイス対応、複数モデルとモダリティをホストする推論エンジンloom-serveが含まれるとREADMEは説明しています。モデル実装はモデル側が提供し、Loomサービスは実行、バッチ処理、常駐、スケジューリングを担います。

## 目的・背景

- コンパイラとランタイムをモデル実装から分離し、モデルプログラムを追加・交換できる構成をREADMEは説明しています。READMEには、プロジェクトはtech previewでインターフェースとターゲット対応が変化中であり、ROCmスタックの公式コンポーネントではないと記されています。

## 依存関係

- READMEによると、ネイティブAMDアクセスにはlibamdfとOSドライバーを使い、ROCm SDKやROCrのインストールは不要です。Vulkan実行にはシステムのVulkan実装が必要です。SDKの詳細な依存関係はREADMEでは確認できません。

## 実行条件

- CPU、Vulkan、ネイティブAMD GPUおよびXDNAの実行経路がREADMEに記載されています。現行の対応ターゲットは公式ターゲットガイドを参照するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはインストール・サービング・作成方法を公式Loomドキュメントに、SDK取得を「Get the SDK」に案内しています。README自体には具体的な導入コマンドや実行手順はありません。

## 変更履歴

- 2026-12-16: 初回登録
