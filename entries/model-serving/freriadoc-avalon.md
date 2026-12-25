---
name: "Avalon"
genre: "model-serving"
url: "https://github.com/freriadoc/Avalon"
repo: "freriadoc/Avalon"
license: "MIT"
stars: 682
language: "C++"
created: "2026-10-09"
updated: "2026-12-24"
forks: 97
open_issues: 100
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 302220
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能値は作者による測定報告で、独立検証は確認できていません。提示されたREADME部分には導入・起動手順と対応OSの記載がありません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2123613809659040061"]
fetched_at: "2026-12-25T09:49:22.348112+00:00"
---

# Avalon

## 出来ること

- READMEでは、RAM上に独自のエキスパートキャッシュを保持し、GPUキャッシュと組み合わせて大規模なMoEモデルを推論する仕組みを説明しています。GPUに載らないエキスパートはCPUで計算し、必要に応じてRAMまたはディスクから読み込む構成です。README記載の速度・コンテキスト長は作者による測定報告です。

## 目的・背景

- READMEによると、Avalonはllama.cppのフォークで、システムRAMにエキスパートを置きながらコンシューマー向けGPUでQwen3.8-Flash-Nextなどを動かすために開発されています。作者はRAMのページキャッシュが他プロセスに追い出されることや、GPUドライバーの登録メモリー制限を課題として挙げ、独自のRAMキャッシュとLRU管理を説明しています。

## 依存関係

- READMEに明記されている構成例はAMD GPUとROCmです。記載された主要ベンチマーク環境はRX 7900 XT、Ryzen 7 3800XT、64 GB DDR4、PCIe 3.0です。提示されたREADME部分では、ビルド依存パッケージや対応OSを確認できません。

## 実行条件

- READMEでは、モデルのエキスパートをRAMに保持できない場合はディスクから読み込むと説明し、速度はRAM容量やディスクに依存するとしています。`GGML_CUDA_MOE_ARENA_MARGIN_MB=N`で起動時に残すRAM量を設定でき、`GGML_CUDA_MOE_ARENA_MB=N`でアリーナ容量を指定できます。READMEの性能値は作者の測定条件に基づく報告で、独立実測ではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME部分には、ビルド・導入・サーバー起動の具体的な手順はありません。RAMアリーナの設定例として、`GGML_CUDA_MOE_ARENA_MARGIN_MB=8192`のように環境変数を指定する方法が記載されています。

## 変更履歴

- 2026-12-25: 初回登録
