---
name: "Apex-35B-V1.0"
genre: "other"
url: "https://huggingface.co/Apexintelligence-AI/Apex-35B-V1.0"
model: "Apexintelligence-AI/Apex-35B-V1.0"
license: "apache-2.0"
downloads: 1590
likes: 110
created: "2026-10-28"
updated: "2026-10-29"
flags: ["unverified"]
risk_notes: "ベンチマーク値や説明された機能・効果は配布者の報告であり、独立検証は未確認。BF16版は約72 GBで、全コンテキスト長の実行条件として配布者は141 GB以上の単一GPU等を記載している。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2119702113357861034"]
fetched_at: "2026-12-15T08:42:59.968842+00:00"
---

# Apex-35B-V1.0

## 出来ること

- 公式モデルカードは、35B総パラメータ・約3B活性化のMoEモデルとして、コーディング、質問応答、検索、ツール利用、およびAI・計算科学・ロボティクスシミュレーションの研究用途を挙げている。長さ262,144トークンのコンテキスト（入力と出力の合計）と動的なthinking modeも記載されている。これらの機能・性能の説明は配布者によるもので、独立した実用確認は未実施。

## 目的・背景

- 配布者によれば、Qwen3.6-35B-A3Bを基盤に独自データと研究軌跡で追加学習し、自動研究システム「Apex Research」を使った再帰的自己改善を開発に取り入れたモデル。研究タスクや汎用利用を目的としているという説明は配布者の主張。

## 収録ファイル

- 対象リポジトリにはBF16 safetensors（約72 GB）、チャットテンプレート等がある。配布者は別リポジトリApex-35B-V1.0-GGUFにBF16および28種の量子化版を案内している。投稿にはAxionモデルと論文へのリンクもあるが、本候補の対象外のためここでは扱わない。

## 実行条件

- 公式READMEはPython 3.12を各推論フレームワークで、Python 3.13をvLLMとTokenSpeedで試したと記載。BF16重みは約72 GB。配布者の説明では、全コンテキスト長で単一GPU実行する場合は141 GB以上のGPUメモリが必要で、より少ないメモリではテンソル並列数を増やす。CUDA・ドライバー・フレームワークの条件と既知の制約は公式READMEを参照。実機での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEには、Transformersの `pip install "transformers[serving]>=5.21.0" pillow torchvision` に続けて `transformers serve Apexintelligence-AI/Apex-35B-V1.0 --port 8000` を実行する例がある。また、llama.cpp用GGUFの例として、GGUFリポジトリからQ4_K_Mファイルを取得し、`llama-server -m Apex-35B-V1.0-Q4_K_M.gguf --jinja -ngl 99 -c 32768 --port 8000 --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0` を起動する手順を掲載。モデル取得・コード実行はこの確認では行っていない。手順の出典は[公式README](https://huggingface.co/Apexintelligence-AI/Apex-35B-V1.0/blob/main/README.md)。

## 変更履歴

- 2026-12-15: 初回登録
