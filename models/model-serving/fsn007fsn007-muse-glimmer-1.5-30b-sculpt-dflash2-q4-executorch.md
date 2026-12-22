---
name: "Muse-Glimmer-1.5-30B-Sculpt-dflash2-q4-ExecuTorch"
genre: "model-serving"
url: "https://huggingface.co/fsn007fsn007/Muse-Glimmer-1.5-30B-Sculpt-dflash2-q4-ExecuTorch"
flags: ["unverified"]
risk_notes: "Hugging Faceの対象カードとファイル一覧は直接取得できず、構成と手順は作者のGitHub READMEおよびRUN.mdで確認した。128K・260KはRTX 4090、512K・1MはH100の作者報告。長文条件間の倍率には機材差がある。"
model: "fsn007fsn007/Muse-Glimmer-1.5-30B-Sculpt-dflash2-q4-ExecuTorch"
downloads: 9
likes: 0
created: "2026-12-19"
updated: "2026-12-19"
license: "apache-2.0"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134537791832830257"]
fetched_at: "2026-12-21T07:53:40Z"
---

# Muse-Glimmer-1.5-30B-Sculpt-dflash2-q4-ExecuTorch

## 出来ること

- Muse-Glimmer-1.5-30B INT4のExecuTorch CUDA向けSculptAttention＋DFlash-2構成。作者によると長い入力のprefillで13のglobal-attention層を疎な計算に置き換える。decode、sliding-window層、draftモデルは変更しない。作者計測では4090で約129K入力のTTFTが34.67秒から24.32秒、H100で約1M入力が761.6秒から216.7秒。難しい複数箇所検索では品質低下が報告されている。

## 目的・背景

- 長文入力時の最初の出力までの待ち時間を短縮する研究用エクスポート。学習を追加せずTriton演算とExecuTorchのパッチを利用する。作者の小規模評価では既定設定の複数箇所検索に損失があり、Q4＋DFlash-2の品質評価は個別条件で結論不十分。260Kの品質は未測定。

## 収録ファイル

- 作者のREADMEとRUN.mdによれば、配布エクスポートはmodel.pteとaoti_cuda_blob.ptdの組。両方を同じディレクトリに置く。対象カードの実ファイル一覧は取得できていない。

## 実行条件

- 作者の実行手順はmuse-inference 0.1.0rc6。計測環境はRTX 4090 24 GBまたはH100 80 GB。GPUメモリは文脈長に依存し、作者報告では260KのSculpt実行時に23.1 GB。CUDA向けで、他OS・GPUでの動作条件は不明。再エクスポートには指定のExecuTorchコミット、CUDA 13.2、PyTorch 2.15.0+cu132、Triton 3.9.0、Python 3.11などを使用。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者のRUN.mdに従い、model.pteとaoti_cuda_blob.ptdを同じディレクトリに配置する。pip install muse-inference==0.1.0rc6 を実行し、muse-inference serve --model <EXPORT_DIR>/model.pte --port 8765 --context 135000 --prefix-cache-entries 0 --concurrency 1 --dflash --dflash-n-draft 15 で起動する。contextは入力と出力の合計を収める値に設定する。APIは http://localhost:8765/v1/chat/completions 。

## 変更履歴

- 2026-12-22: 初回登録
