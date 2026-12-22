---
name: "sculptattention-executorch"
genre: "model-serving"
url: "https://github.com/fsn007fsn007/sculptattention-executorch"
repo: "fsn007fsn007/sculptattention-executorch"
flags: ["unverified"]
risk_notes: "研究版。速度・品質は作者の測定報告。既定設定では複数needle検索で品質低下が報告され、260Kの品質は未測定。128K付近はRTX 4090、1M付近はH100での測定のため倍率の直接比較には注意。"
stars: 2
forks: 1
open_issues: 0
size_kb: 320
language: "Python"
created: "2026-12-19"
updated: "2026-12-19"
archived: false
license: "Apache-2.0"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134537791832830257"]
fetched_at: "2026-12-21T07:54:09.023720+00:00"
---

# sculptattention-executorch

## 出来ること

- ExecuTorch CUDAのglobal-attention 13層にSculptAttentionを組み込むパッチとTriton演算を提供する。Muse-Glimmer-1.5-30B INT4のprefillを対象とし、decode、sliding-window層、draftモデルは変更しない。作者報告ではRTX 4090で129,261トークンのTTFTが34.67秒から24.32秒に短縮された。

## 目的・背景

- 長い入力の最初の出力までの待ち時間を短縮する研究実装。作者の測定では単一needle検索は同等だったが、複数needleなどの難しい検索では既定設定で品質が低下した。

## 依存関係

- CUDA 13.2、torch 2.15.0+cu132、ExecuTorchの指定コミット、muse-inference 0.1.0rc6。パッチはExecuTorchに適用する。配信には既存のmuse-inferenceを使用する。

## 実行条件

- exportにはGPUが必要。4090 24 GBでq4 KVを使った260K付近の測定例がある。512K～1Mの測定にはH100 80 GBを使用。参照実装のCPUチェックも用意されている。ライセンスはApache-2.0。ExecuTorch由来の通知は維持される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのdocs/BUILD.mdに従い環境を準備する。ExecuTorchをコミット3c0b0e2a0cee5d5915c3f3c3ab3261b74d01d574に固定し、`bash integrate/apply.sh "$ET_DIR"`でパッチを適用する。ET_DIR、MODEL_DIR、DRAFT_GGUF、OUT_DIRを設定して`bash scripts/export_dflash2_sculpt_q4.sh`を実行する。配信は`muse-inference serve --model "$OUT_DIR/dflash2_sculpt_q4/model.pte" --context 270000 --prefix-cache-entries 0 --dflash --dflash-n-draft 15`。

## 変更履歴

- 2026-12-22: 初回登録
