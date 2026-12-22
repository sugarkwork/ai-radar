---
name: "Kimi-Weaver"
genre: "model-serving"
url: "https://github.com/operantboog/Kimi-Weaver"
flags: ["unverified"]
risk_notes: "速度・品質・検証状態は作者の報告。実用性と再現性は未確認。モデル重みの直接配布URLとライセンス条件は添付READMEだけでは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "operantboog/Kimi-Weaver"
stars: 1
forks: 0
open_issues: 0
size_kb: 1356
language: "C++"
created: "2026-12-18"
updated: "2026-12-19"
archived: false
license: "unknown"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134525465456963779"]
fetched_at: "2026-12-21T08:45:59.101462+00:00"
---

# Kimi-Weaver

## 出来ること

- Kimi K3.1 ProのGGUFモデルを4 GPUで分散推論するエンジン。Ampere版は24 GB GPU 4枚、Blackwell版はRTX PRO 6000 Max-Qと24 GB GPU 3枚を対象とする。作者報告ではBlackwell版の読み込み速度は192.1 / 176.8 tok/s、生成速度は25.1–28.1 tok/s、最大コンテキストは163,840。

## 目的・背景

- llama.cppを基盤に、頻繁に使うエキスパートをVRAMに置き、残りを固定ホストメモリからPCIe経由で転送する構成。DirectStore、先読み、非対称GPUスケジューリングを利用する。

## 依存関係

- READMEではllama.cpp、ggml-cuda、GGUFを利用。別途約488.4 GiBの47シャード、DSpark-Q8_0、mmproj-F16が必要とされる。

## 実行条件

- 作者の構成はASRock Rack ROMED8-2T、EPYC 7543、512 GB DDR4 ECC、PCIe 4.0 ×16を4系統。高速NVMeに約500 GBの空き、ホスト空きRAM 19 GiB以上、各GPUの空きVRAM 512 MiB以上、swap無効が前提。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GPU構成に応じてampere/またはblackwell/を選ぶ。2. 47シャードとDSpark-Q8_0、mmproj-F16を同じNVMe上のディレクトリに置く。3. README指定のLinux条件としてswapを無効化し、CUDA_DEVICE_ORDER=PCI_BUS_IDとNVreg_EnablePCIERelaxedOrderingMode=1を設定する。4. Blackwell版ではgenerate_source_index.pyでsource-index.tsvを生成する。5. 各版のセットアップガイドを参照してビルド・起動する。

## 変更履歴

- 2026-12-22: 初回登録
