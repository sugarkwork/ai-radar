---
name: "Qwen4-35B-A3B Uncensored STQ Basalt（8GB/12GB/16GB）"
genre: "model-serving"
url: "https://huggingface.co/svpak/Qwen4-35B-A3B-Uncensored-STQ-12GB-16GB-Basalt"
model: "svpak/Qwen4-35B-A3B-Uncensored-STQ-12GB-16GB-Basalt"
license: "apache-2.0"
downloads: 25427
likes: 7
created: "2026-12-22"
updated: "2026-12-24"
flags: ["unverified"]
risk_notes: "作者の測定はRTX 5080のVRAMを制限して実施。実際の8GB/12GB GPUでは未検証。速度は空きRAMに依存し、作者は8GB版で十分な空きRAMがある条件の速度を測定していない。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/HeLi8866/status/2136493217449419135"]
fetched_at: "2026-12-25T22:10:18Z"
---

# Qwen4-35B-A3B Uncensored STQ Basalt（8GB/12GB/16GB）

## 出来ること

- 作者は、Qwen4-35B-A3Bを元にした8GB・12GB・16GB向けSTQ量子化版を配布しており、Basaltで画像入力を含む利用ができると説明しています。作者の8GB版測定では、RTX 5080のVRAMを制限した環境でピーク7.2GiB、物語生成188 tok/s、Pythonコード生成89 tok/s、短い推論課題103 tok/sを報告しています。いずれも独立した実機検証ではなく、作者の測定値です。

## 目的・背景

- 作者は、元のSTQパックから100個のattention projectionを置き換えて無検閲版を作成し、ルーティングされたexpertは変更していないと説明しています。8GB版は2.50 bpwで、作者のBF16比較ではsame top token 89.74%と記載されています。この比較値には量子化に加えて無検閲化の変更も含まれます。

## 収録ファイル

- モデルカード記載のBasaltファイルは、8GB向け2.500 bpw（24.7 GiB）、12GB向け2.750 bpw（25.6 GiB）、16GB向け3.000 bpw（26.6 GiB）。ファイルが必要VRAMより大きい理由について、作者は各ファイルにSSDから読む10.7 GiBのn-gram tableがあると説明しています。

## 実行条件

- 作者の記載ではNVIDIA Blackwell（RTX 50xx）とBasalt v0.7.3以上が必要で、32GB RAMとNVMe SSDを推奨。8GB・12GB版でVRAM不足になる場合はmax-contextを下げるよう案内しています。作者は実際の8GB/12GBカードでの検証はしていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのLaunch欄にBasalt起動例があります。8GB版は `basalt serve Qwen4-35B-A3B-Uncensored-STQ-2.500bpw-8GB.basalt --max-running 1 --max-context 131072 --kv nvfp4 --drafter mtp --ple-io direct --vision dynamic --ram-reserve-mib 4096`。ファイル名や設定は配布元のモデルカードを参照してください。

## 変更履歴

- 2026-12-25: 初回登録
