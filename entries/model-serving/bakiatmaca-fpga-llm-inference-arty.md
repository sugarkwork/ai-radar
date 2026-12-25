---
name: "FPGA LLM Inference on Arty A7-100T"
genre: "model-serving"
url: "https://github.com/bakiatmaca/fpga-llm-inference-arty"
repo: "bakiatmaca/fpga-llm-inference-arty"
stars: 7
forks: 1
open_issues: 0
size_kb: 44756
language: "VHDL"
created: "2026-12-08"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/crazyMLguy/status/2136268031546511674"]
fetched_at: "2026-12-25T05:15:02.610855+00:00"
---

# FPGA LLM Inference on Arty A7-100T

## 出来ること

- Digilent Arty A7-100T上でMicroBlaze V（RV32IMF）と専用アクセラレータを使い、stories15MとSmolLM2-135M-Instructを推論する。READMEによると40ステップ測定でそれぞれ約53 token/s、約5.2 token/s。SmolLM2はChatMLによる複数ターンに対応する。著者報告の値であり、独立実測は行っていない。

## 目的・背景

- CPUを内蔵しないArtix-7ボードでLLMを動かす構成。著者は行列ベクトル積、SwiGLU、attentionとsoftmax、活性化量子化、argmaxをハードウェア側に配置している。stories15Mの約53 token/sはソフトコア単独時の4.4秒/tokenとの比較で約233倍に相当する。比較対象は同ボードのソフトコア単独実行。

## 依存関係

- Vivado / Vitis 2025.2、Vitis HLS、Python 3、xsdb、Ethernet接続、UART端末を使用する。READMEの例ではホスト側にipとminicomを使用。モデル変換には対応する重みとトークナイザーが必要。Pythonパッケージの具体的な一覧はREADMEに記載されていない。

## 実行条件

- Arty A7-100T（256 MB DDR3、16-bit bus）、90.909 MHzのMicroBlaze V、81.25 MHzのアクセラレータを使用。greedy decodingのみでtemperatureとtop-pは非対応。コンテキスト長はstories15Mが256、SmolLM2が1536トークン。電源投入ごとにEthernetでモデルを再転送する。UARTは9600 baud。README記載のライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ直下からbitstreams/matvec_i8_v6.1.bitをxsdbで書き込む。tools/export_lqf.pyでモデルをLQFに変換する。xsdbのtargetsでMicroBlaze Vを選び、tools/bin/eth_model_loader.elfをdowしてconを実行する。ホストのネットワークインターフェースとARP設定を合わせ、tools/eth_load.pyでモデルをDDR3へ転送する。9600 baudでUARTを開き、runtime/inference_rtのruntime_config.hで対象モデルの定義を有効にしてVitisから実行する。転送後にFPGAを再書き込みするとモデルの再転送が必要。

## 変更履歴

- 2026-12-25: 初回登録
