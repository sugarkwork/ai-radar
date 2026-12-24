---
name: "Llama-V-JEPA-LM"
genre: "eval"
url: "https://github.com/kkt94/Llama-V-JEPA-LM"
flags: ["unverified"]
risk_notes: "ベンチマーク値や比較結果はREADMEの作者側報告で、独立した再測定は確認していない。提示されたREADME範囲には依存関係、実行環境、具体的な実行手順の記載がないため不明。"
repo: "kkt94/Llama-V-JEPA-LM"
stars: 13
forks: 0
open_issues: 0
size_kb: 695
language: "Python"
created: "2026-11-13"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 12
commits_90d: 22
commit_cadence: "weekly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123151760605032516"]
fetched_at: "2026-12-24T07:44:17.105011+00:00"
---

# Llama-V-JEPA-LM

## 出来ること

- READMEによると、固定したV-JEPA 2.1動画エンコーダとQwenまたはLlama系言語モデルを組み合わせ、動画内の動きの方向・速度・順序・カメラ移動・状態変化を扱う動画言語モデルを学習する。学習では通常のキャプション・質問応答データに加え、動画の反転、ミラー、速度変更、イベント順序変更などから作る反実仮想例を用いる。

## 目的・背景

- READMEでは、キャプションや通常の質問応答だけではモデルが動的変化を十分に読み取らず、質問された属性を取り出す学習に留まるという問題意識を説明している。変換前後で映像の内容を保ちながら答えだけが変わる例を使い、場面の内容と動きの変化を区別させる設計としている。

## 依存関係

- READMEに記載された構成要素は、V-JEPA 2.1動画エンコーダ、学習対象のQwenまたはLlama言語モデル、スペクトルブリッジ（固定PCA回転・再スケーリングと学習可能MLP）。実行時のソフトウェア依存関係は提示されたREADME範囲から確認できない。

## 実行条件

- READMEは学習計算量の例としてH100時間を示しているが、提示された範囲では各モデルの表が途中で終わっており、具体的な実行条件や必要GPU数を確認できない。推論については、2026年12月の更新としてHugging Faceによるバッチ推論、FlashAttention 2、vLLM、SGLang、TokenSpeedへの対応を記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME範囲には、環境構築や推論・学習の具体的なコマンドは確認できない。

## 変更履歴

- 2026-12-24: 初回登録
