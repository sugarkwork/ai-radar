---
name: "NemoChonk-Nano-95B-A7B-chonk-GGUF"
genre: "model-serving"
url: "https://huggingface.co/V3sr/NemoChonk-Nano-95B-A7B-chonk-GGUF"
model: "V3sr/NemoChonk-Nano-95B-A7B-chonk-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "unverified。実用・再現性は未確認。対象のHugging Faceモデルカードは取得できず、ファイル構成と条件は作者のGitHub READMEに基づく。速度・品質の数値は作者の報告であり独立実測ではない。重みの利用条件はMistralのライセンスを確認すること。"
downloads: 107461
likes: 3
created: "2026-12-18"
updated: "2026-12-21"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134140170987286945"]
fetched_at: "2026-12-22T14:02:33Z"
---

# NemoChonk-Nano-95B-A7B-chonk-GGUF

## 出来ること

- NemoChonk 95BのGGUF重みをローカル推論に利用できる。作者のchonk.cppは頻繁に使うMoEのexpertをVRAMに置き、残りをシステムRAMに保持する。画像入力には別途対応するmmprojが必要とREADMEは説明している。

## 目的・背景

- 大規模MoEモデルを限られたGPUメモリで実行するための配布物。作者はNVIDIA GPU 12〜32 GBでの実行例を掲載している。速度はGPU、RAM、PCIe、入力条件に依存し、掲載値の独立再現は未確認。

## 収録ファイル

- 作者READMEが対象リポジトリにリンクするファイルはQ8_0-MXFP4（53.38 GB）、Q6_K-MXFP4（52.19 GB）、DualBank-H128-IQ3_S（42.38 GiB）、任意のMTP draft（1.80 GiB）。画像用projectorはggml-orgの別配布物。READMEにはSHA-256も掲載されている。

## 実行条件

- chonk.cpp v2.0.2のREADMEは64-bit Python 3.10以上、CUDA対応NVIDIAドライバ、AVX2・FMA・F16C・BMI2対応x86-64 CPUを要求する。Q8_0またはQ6_KにはシステムRAM約64 GB、Compact版には約48 GBを推奨。Windows PowerShellとLinux Bashの導入手順がある。chonk.cppのMITライセンスはモデル重みには適用されない。元モデルのライセンスにはModel as a Serviceや一定規模以上の売上に関する商用ライセンス条件と例外がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者のREADMEに従いchonk.cpp v2.0.2を導入する。Q8_0-MXFP4と任意のMTP draftをインストール先の外に配置し、そのフォルダで `chonk -m NemoChonk-Nano-95B-A7B-Preview-Q8_0-MXFP4.gguf -md mtp-NemoChonk-Nano-Q3Kout-Q2Kexp.gguf -c 8192 -np 1` を実行する。ポート8080のGET /healthがHTTP 200を返せば起動準備完了とされる。実行は未検証。

## 変更履歴

- 2026-12-22: 初回登録
