---
name: "TokenWing"
genre: "model-serving"
url: "https://github.com/runmyai/tokenwing"
repo: "runmyai/tokenwing"
license: "MIT"
stars: 123
language: "C++"
created: "2026-11-09"
updated: "2026-12-24"
forks: 9
open_issues: 10
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 95
size_kb: 37037
archived: false
flags: ["unverified"]
risk_notes: "速度やllama.cppとの出力差に関する記述はREADME作者の説明で、独立した実測としては確認していない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mapte_fireball/status/2123320410809004320"]
fetched_at: "2026-12-24T22:23:17.928185+00:00"
---

# TokenWing

## 出来ること

- READMEによると、Mixture-of-Experts（MoE）モデルの次層で使う専門家を予測し、NVMeからRAM/VRAMへ先読みして、メモリ容量を超えるモデルを実行する仕組みを提供する。README記載の機能には、専門家キャッシュ、空きRAMの弾力的利用、VRAMへの専門家保持、GPUレイヤー配置、複数GPU、ディスクへのチャット状態保存、autotuner、OpenAI互換APIを備えたllama-serverがある。

## 目的・背景

- READMEでは、モデル全体をメモリに保持せず、MoEモデルが各トークンで使う専門家を先読みしてSSDから読み込むことで、メモリ容量の制約を緩和する設計と説明している。必要な専門家はCPU/GPUがRAMまたはVRAMから読むため、メモリ速度は引き続き性能に関係するとしている。

## 依存関係

- READMEはllama.cppベースと記載。利用にはNVMe SSD（PCIe 3.0以上を推奨）と、WindowsまたはLinuxが必要。16 GB RAMで3モデルをCPUのみで実行できるとの記載がある。GPUはNVIDIA、AMDまたはCPUのみの構成に対応すると説明されている。

## 実行条件

- README記載の対応モデルはFlint 40B（Q4_K_XL、約25 GB）、Ling 3.0 Flash（MXFP4、約70 GB）、Qwen 3.8 Flash Next（3.5 bpw、約84 GB）。起動の概要は、Releasesから環境向けzipを取得し、モデルを取得後に `autotuner --file <model>` を実行し、出力された `recommended_args` を使って `llama-server -m <model> -c 32768` を起動する手順。モデル別の完全なコマンドはREADMEからリンクされたGetting startedにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ReleasesからPC向けzipを取得する。2. README記載のモデルのいずれかを取得する。3. `autotuner --file <model>` を実行し、出力された `recommended_args` を使って `llama-server -m <model> -c 32768` を起動する。llama-serverはOpenAI互換APIを提供するとREADMEに記載されている。

## 変更履歴

- 2026-12-24: 初回登録
