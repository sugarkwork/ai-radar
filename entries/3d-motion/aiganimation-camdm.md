---
name: "Taming Diffusion Probabilistic Models for Character Control (CAMDM)"
genre: "3d-motion"
url: "https://github.com/AIGAnimation/CAMDM"
license: "unknown"
flags: ["unverified"]
risk_notes: "デモの現在の動作、実用性、再現性は未確認。READMEの性能値は論文での報告として記載されており、独立実測ではない。 GitHub APIでライセンスを確認できていません。"
repo: "AIGAnimation/CAMDM"
stars: 311
forks: 32
open_issues: 1
size_kb: 103806
language: "C#"
created: "2024-04-23"
updated: "2026-10-01"
archived: false
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2134076254546522608"]
fetched_at: "2026-12-23T01:55:11.375805+00:00"
---

# Taming Diffusion Probabilistic Models for Character Control (CAMDM)

## 出来ること

- 拡散モデルを使い、入力された操作信号に応じてキャラクターの動きを生成するUnityデモ。READMEでは、任意の移動スタイルを単一モデルで操作できると説明されている。

## 目的・背景

- キャラクターの方向や移動スタイルが途中で変わる操作に対応するため、ポーズ履歴と要求された軌道・スタイルをモデルへ入力して次の動作区間を予測し、その結果を次回予測の履歴に加える方式を採用。機能説明は作者によるREADMEの記述。

## 依存関係

- UnityデモとPyTorchの学習コードを公開。学習済みチェックポイントをONNX形式へ変換し、対応するモデル設定JSONとともにUnityプロジェクトへ取り込む手順が示されている。

## 実行条件

- READMEは、実行可能プログラムのダウンロード先としてプロジェクトページとリリースページを案内している。論文では既定設定で3060 GPUを使い、60 FPS超を達成したと報告。これはREADMEに記された論文の報告であり、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Unityデモの操作: WASDで移動、Fで前進モードと向き固定モードを切り替え、向き固定モードではQ/Eで向きを調整、J/Lでスタイルを切り替え、Left Shiftで走る。独自モデルを使う場合は、チェックポイントをONNXへ変換し、モデル設定JSONとともにUnityプロジェクトへ取り込む。

## 変更履歴

- 2026-12-23: 初回登録
