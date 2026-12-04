---
name: "strata-5090-4070"
genre: "model-serving"
url: "https://github.com/ExTV/strata-5090-4070"
repo: "ExTV/strata-5090-4070"
stars: 39
forks: 5
open_issues: 0
size_kb: 996
language: "Python"
created: "2026-10-02"
updated: "2026-11-11"
archived: false
license: "unknown"
commits_30d: 5
commits_90d: 25
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ai_hakase_/status/2120686021117366339"]
fetched_at: "2026-12-04T21:24:43.257954+00:00"
---

# strata-5090-4070

## 出来ること

- Strata v0.2.1に8つのパッチと専用設定を適用し、Qwen3.8-Flash-Nextをローカルで配信する構成です。READMEではOpenAI互換のchat completionsとAnthropic互換のmessages、画像入力、ツール呼び出しを説明しています。性能・品質の数値は作者による2026-11-10の測定報告で、対象PC、モデルファイル、設定などの条件付きです。

## 目的・背景

- READMEによると、RTX 5090とRTX 4070 Ti SUPER、RAM 31 GBの特定構成で使うためのカスタムビルドと調整済み設定です。上流Strataとの速度・長文コンテキスト比較や品質評価も掲載されていますが、記載された比較結果は作者の報告です。

## 依存関係

- README記載のビルド要件はLinux、NVIDIAドライバー、CUDA toolkit（nvcc）、cmake、ninja、git、patch、curl、Python 3.10以降です。インストール手順では上流Strata v0.2.1をcloneし、パッチを適用してエンジンとvision helperをビルドします。

## 実行条件

- README記載の想定GPUはRTX 5090または別の32 GB Blackwellカードと、16 GBのNVIDIAカードです。RAMは32 GB、空き容量約140 GBの高速NVMeを要求しています。デスクトップ環境で起動するとRAM使用量と速度に影響するという作者の説明もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneしてinstall.shを実行し、指定されたモデル・補助ファイルを取得してprepare.shを実行した後、launchers/flash-next-262k.shを起動する流れです。実行にはREADME記載のGPU、RAM、ディスク、Linuxおよびソフトウェア要件を確認してください。

## 変更履歴

- 2026-12-04: 初回登録
