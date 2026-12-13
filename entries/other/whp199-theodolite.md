---
name: "Theodolite"
genre: "other"
url: "https://github.com/whp199/theodolite"
repo: "whp199/theodolite"
stars: 41
forks: 5
open_issues: 2
size_kb: 122522
language: "Python"
created: "2026-10-16"
updated: "2026-12-13"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/ai_hakase_/status/2121456595821367691"]
fetched_at: "2026-12-13T15:23:14.905587+00:00"
---

# Theodolite

## 出来ること

- 公式READMEでは、Gemma-4-31B-it向けのインタラクティブな解釈可能性ワークベンチとして説明されている。ニューロンを調べるAtlasとCensus、モデルの重みを編集するLevelling、トークンごとの生成過程を調べるMind Padを備えると記載。Levellingでは検証した編集をllama.cpp GGUF LoRAアダプターへ出力でき、Atlasのレシピはllama.cppのステアリングベクトルとして出力できるとREADMEが説明している。

## 目的・背景

- READMEは、モデルの内部表現を調べる学習・研究用ワークベンチとして紹介している。Rubrics（平易な説明）とThe Apparatus（数式・生値・出典・操作）の表示を切り替えられると記載。ここに記した機能・効果はREADMEの説明に基づく。

## 依存関係

- READMEに記載された対象モデルはGemma-4-31B-it。単一の32 GB GPUでの利用と、GPUを使わないCPUスタンドインがREADMEに記載されている。Levelling内のLLM ScientistはClaude Code、Codex、Gemini / Antigravity、またはローカルのOpenAI互換サーバーを利用すると説明されている。

## 実行条件

- READMEはGemma-4-31B-itの4-bit QAT版を単一の32 GB GPUで扱う構成と、GPUなしのCPUスタンドインを記載している。OS、導入手順の詳細、必要な依存パッケージはこのREADME抜粋からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startへのリンクは示されているが、添付されたREADME本文はQuick Startの手順に到達する前に途切れているため、具体的な起動コマンドは記載しない。画面機能としては、Levelling、Mind Pad（#/pad）、Atlas（#/atlas）が案内されている。

## 変更履歴

- 2026-12-13: 初回登録
