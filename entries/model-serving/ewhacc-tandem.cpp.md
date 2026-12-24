---
name: "tandem.cpp"
genre: "model-serving"
url: "https://github.com/ewhacc/tandem.cpp"
repo: "ewhacc/tandem.cpp"
license: "MIT"
stars: 300
language: "C++"
created: "2026-11-01"
updated: "2026-12-18"
forks: 43
open_issues: 6
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 459805
archived: false
flags: ["unverified"]
risk_notes: "投稿の「GTX 1070 / i5-6500 / 16GB DDR4でQwen4-35B-A3B、初期30 tokens/s・32Kコンテキストで23 tokens/s、GSQ-RCO-IQ3_XXS」という構成・数値は、提示されたREADMEの測定表では確認できない。README記載のベンチマークは別の構成・モデルファイル・条件による。投稿数値は投稿者側の報告として扱い、独立確認済みの実測としない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/crazyMLguy/status/2133791113056292959"]
fetched_at: "2026-12-24T09:16:29.235409+00:00"
---

# tandem.cpp

## 出来ること

- READMEによると、tandem.cppはllama.cppのforkで、MoEモデルの専門家重みをVRAMキャッシュに置き、CPUでキャッシュミスの一部を処理し、残りをRAMまたはSSDから読むことで、GPUやRAMより大きなモデルを実行する。READMEはllama.cpp対応のMoEモデルを対象としていると説明する。

## 目的・背景

- 大規模MoEモデルがGPUメモリやシステムRAMに収まらない場合にも推論できるよう、使用頻度の高い専門家をVRAMにキャッシュし、ほかをCPU・RAM・SSDに分散する設計。

## 依存関係

- READMEのビルド例はCMakeとCUDAまたはHIPを使用する。NVIDIA向けランチャーtandem-run.pyはPython 3標準ライブラリのみを使うと記載。モデルファイルと、利用する場合はMTP headまたはEAGLE3 draftが必要。

## 実行条件

- README記載のビルド確認環境はUbuntu 22.04/24.04とCUDA 13.0–13.4。WindowsはMSVC 2022とCUDA 13でビルド確認済み（README記載では1台のノートPC）。AMD GPUはHIPビルドに対応し、tandem-run.pyはNVIDIAのみ。サーバーは1ユーザー向け。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCUDAビルド例：`git clone https://github.com/ewhacc/tandem.cpp && cd tandem.cpp`、`cmake -B build -DGGML_CUDA=ON -DCMAKE_BUILD_TYPE=Release`、`cmake --build build -j --target llama-server tandem-server`。ビルド後は `python3 tandem-run.py --model qwen4-35b` などで起動するか、`build/bin/tandem-server -m model.gguf -md draft.gguf` を実行する。モデル取得時はランチャーがコマンドとサイズを表示して確認を求めるとREADMEにある。

## 変更履歴

- 2026-12-24: 初回登録
