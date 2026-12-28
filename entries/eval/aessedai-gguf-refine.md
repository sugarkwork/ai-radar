---
name: "gguf-refine"
genre: "eval"
url: "https://github.com/AesSedai/gguf-refine"
repo: "AesSedai/gguf-refine"
license: "unknown"
language: "Python"
archived: false
flags: ["unverified"]
risk_notes: "README記載のKLD改善値・実行時間は作者の報告で、独立検証されていない。CUDA GPUが必要なのはrefinementであり、codec・planning・patching・CPU testsは不要とREADMEに記載。ライセンスはGitHub API上unknownで、利用条件は確認できない。 GitHub APIでライセンスを確認できていません。"
stars: 4
forks: 1
open_issues: 0
size_kb: 423
created: "2026-11-23"
updated: "2026-12-07"
commits_30d: 14
commits_90d: 23
commit_cadence: "weekly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2137475399294554187"]
fetched_at: "2026-12-28T16:16:27.310005+00:00"
---

# gguf-refine

## 出来ること

- Stock GGUFのブロック形式と固定スケールを保ち、校正アクティベーション由来のHessianを使って量子化コードを最適化する。per-tensorの型割り当てと、native referenceに対するKLD評価にも対応するとREADMEに記載。llama.cppの未改変ビルドで出力を読み込めるとしている。

## 目的・背景

- 量子化後の重み誤差を校正データ由来のHessianで評価し、コードワードの調整や型の割り当てに利用するリポジトリ。MoE routed experts向けのcapture/refine経路も含む。

## 依存関係

- READMEでは、GGUF読み込みに `native/llama.cpp/gguf-py`、ggml quantizerに `native/llama.cpp/build/bin` を使うと説明。refinementはCUDA GPUとTriton kernelsが必要。

## 実行条件

- README記載のsetupは、`native/build.sh`で指定commitのllama.cppをclone・patchしてCUDA buildし、Python仮想環境を作成してeditable installする手順。codec、planning、patching、CPU testsはCUDA GPU不要。GPU refinementの実行条件はGPU型番・VRAM容量を含めREADME抜粋では特定されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのpipelineは、(1) calibration textからdenseまたはMoE expertのGram/Hessianをcaptureし、train/test splitを作る、(2) Hessianとstock codesを使ってgroupごとにcodewordをrefineし、stock GGUFのcopyへ書く、(3) 任意でheld-out errorからbyte budget内の型割り当てをplanする、(4) 同一recipeのstock fileとrefined fileを同じKLD basesで評価する。dense向け例は `examples/run_dense.sh`、Kimi-K3.1向けはREADME記載の専用script群。

## 変更履歴

- 2026-12-28: 初回登録
