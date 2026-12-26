---
name: "Xolotl"
genre: "model-serving"
url: "https://github.com/Indras-Mirror/Xolotl"
flags: ["unverified"]
risk_notes: "README中の速度、品質、ベンチマーク値はリポジトリ作者の報告であり、独立検証されていない。"
repo: "Indras-Mirror/Xolotl"
stars: 642
forks: 88
open_issues: 24
size_kb: 107135
language: "C++"
created: "2026-10-06"
updated: "2026-12-26"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2124383887883112472"]
fetched_at: "2026-12-26T21:06:19.143654+00:00"
---

# Xolotl

## 出来ること

- 複数のモデルエンジンを備え、GGUFとEXL3形式などのモデルを実行できる。OpenAIおよびAnthropic互換のサーバーとして提供するとREADMEに記載されている。XQ、XQT、XQ-EXL3形式はXolotl独自エンジンが必要で、upstream llama.cpp、Ollama、LM Studioでは扱えないとREADMEが説明している。

## 目的・背景

- READMEは、複数のモデルをローカルPC上で実行し、単一の互換サーバーから提供するプロジェクトとして紹介している。速度や品質に関する数値は作者の記載で、独立した実測結果ではない。

## 依存関係

- READMEに記載された導入方法はインストールスクリプトを使い、選択したモデルをHugging Faceから取得してエンジンをビルドする。モデルごとのハードウェア要件や追加依存関係は、READMEが案内するインストール資料を参照。

## 実行条件

- README記載の導入対象はLinux x86_64とNVIDIA GPU、またはWindows 10/11、PowerShell 5.1以降、x86_64とNVIDIA GPU。モデルによって必要なGPU・RAM等が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- LinuxではREADME記載の `curl -fsSL https://raw.githubusercontent.com/Indras-Mirror/Xolotl/main/install.sh | sh` を実行する。WindowsではPowerShellで `irm https://raw.githubusercontent.com/Indras-Mirror/Xolotl/main/install.ps1 | iex` を実行する。インストーラーがPCに合うモデルの選択を案内し、モデルを取得してエンジンをビルドし、起動用ランチャーを作成するとREADMEにある。

## 変更履歴

- 2026-12-26: 初回登録
