---
name: "Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF"
genre: "model-serving"
url: "https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF"
model: "ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿の「5090に2個ロードできる」「条件探索が2倍の速度」は公式モデルカードで確認できず、このモデルの性質としては掲載しない。投稿の「無検閲化」は指定された配布物が無検閲版であることを示す根拠がなく、公式カードもその変更を説明していない。"
downloads: 38854
likes: 242
created: "2026-12-21"
updated: "2026-12-22"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/rS_alonewolf/status/2135414738125566121"]
fetched_at: "2026-12-23T01:04:37Z"
---

# Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF

## 出来ること

- Muse-Glimmer 1.5 30Bの重みを、テンソルごとに量子化形式を割り当てるGSQ-RCO方式でGGUF化したモデル。公式カードではIQ2_XS、IQ2_S、IQ3_XXS、IQ3_Sの4ビルドを公開。画像・動画入力用のperception encoderを持つ元モデルに対応し、llama.cppの利用手順と画像入力例も掲載されている。

## 目的・背景

- 量子化形式を全テンソルで一律にする代わりに、テンソルごとの感度に応じた割当てをサイズ予算内で探索する設計。配布者の評価ではIQ3_XXSのタスク平均はBF16基準93.93に対し93.66（99.7%）、IQ3_Sは98.8%、IQ2_Sは98.1%、IQ2_XSは95.9%。これはモデルカードに記載された配布者側の評価で、独立した再測定ではない。

## 収録ファイル

- 本体GGUFは4種類。公式カード記載のファイルサイズ／llama.cppで全層をGPUに載せた場合の重み容量は、IQ2_XS 10.99 GB／8.30 GB、IQ2_S 11.81 GB／9.12 GB、IQ3_XXS 12.63 GB／9.94 GB、IQ3_S 13.44 GB／10.75 GB。トークン埋め込みは各ビルドで2.69 GB、llama.cppではシステムメモリに置かれる。画像用mmprojはBF16 3.85 GBまたはQ8_0 2.06 GB。投機的デコード用DFlashドラフトは1.65 GBで別ファイル。

## 実行条件

- 公式カードにはmacOS/Linux向けインストール、WindowsのWinGet、ソースビルド、およびDocker、vLLM、Ollama等の起動例がある。必要VRAMやRAMはコンテキスト長、KVキャッシュ、GPUオフロード、画像用mmproj等で変わるため、記載された重み容量だけでは実行可否を確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードのllama.cpp例（IQ2_S）：Windowsでは `winget install llama.cpp`、macOS/Linuxでは `curl -LsSf https://llama.app/install.sh | sh` の後、`llama serve -hf ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF:IQ2_S` でローカルサーバーを起動。CLI実行は `llama cli -hf ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF:IQ2_S`。カードには他の量子化タグや別ランタイムの例もある。

## 変更履歴

- 2026-12-23: 初回登録
