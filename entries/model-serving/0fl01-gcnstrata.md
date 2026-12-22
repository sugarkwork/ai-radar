---
name: "GCNStrata"
genre: "model-serving"
url: "https://github.com/0FL01/GCNStrata"
repo: "0FL01/GCNStrata"
license: "unknown"
stars: 5
language: "C++"
created: "2026-10-06"
updated: "2026-12-21"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 251292
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマーク値、モデル実行結果、性能目標の達成状況は独立検証しておらず、利用環境での実用性・再現性も未確認。ライセンスは確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2135002621215674409"]
fetched_at: "2026-12-21T22:58:30.386405+00:00"
---

# GCNStrata

## 出来ること

- READMEによると、GCNStrataは4基のAMD Instinct MI50 GPU上でMistral 5 NemoChonk Nano 95B-A7Bを動かすネイティブエンジン。ルーティングされたexpertをHBMに保持し、出力分を含む500,000トークンのコンテキストとモデルのMTP headをサポートすると説明されている。Swift Qwen4 35B-A3B Horizon61は別系統のマルチモーダル代替として案内されている。

## 目的・背景

- READMEは、単一ストリームの英語による推論・ツール利用コーディングにおける「time to correct result」の短縮を目標としている。200 tokens/sは測定済みのリリース性能ではなく研究目標と明記されている。D9とD10の表を含むが、README自身が小規模な差や追加の解決例をエンジンの性能向上の証明とはしていない。

## 依存関係

- READMEにあるD10単独ビルド手順では、gfx906向けHIPとrocBLASを使い、GGMLなしでビルドすると説明されている。詳細なホスト要件や任意プローブはdocs/INSTALL.md、HIP互換ビルドはdocs/AMD_HIP.mdを参照するよう案内されている。

## 実行条件

- READMEが説明するNemoChonk Nano H5の対象はAMD Instinct MI50 GPU 4基（各16 GiB、Vega20 / gfx906）。ホスト側の実行条件は添付READMEだけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のD10単独ビルド手順:
```sh
cmake -S . -B build-gfx906 \
  -DSTRATA_NEMO_ONLY=ON -DSTRATA_NEMO_PIXTRAL=ON \
  -DSTRATA_HIP_GFX906=ON \
  -DCMAKE_HIP_ARCHITECTURES=gfx906 \
  -DSTRATA_BUILD_TESTS=OFF \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build-gfx906 --parallel 2
```
READMEはこの設定で`strata-nemo`と`pixtral.so`をビルドすると説明している。ビルド・実行は独立確認していない。

## 変更履歴

- 2026-12-22: 初回登録
