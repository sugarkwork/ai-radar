---
name: "Qwen3.8-Flash-Next-Uncensored-GGUF"
genre: "model-serving"
url: "https://huggingface.co/orcarouter/Qwen3.8-Flash-Next-Uncensored-GGUF"
model: "orcarouter/Qwen3.8-Flash-Next-Uncensored-GGUF"
license: "other"
downloads: 237981
likes: 1788
created: "2026-08-26"
updated: "2026-12-24"
flags: ["malicious", "unverified"]
risk_notes: "配布者は拒否応答を抑制するabliteration済みモデルと説明し、元モデルが拒否する有害・違法な依頼にも応じると記載しています。用途として安全性研究・レッドチーム等を挙げています。 モデルカードの記載では、重みファイルへのアクセスにHugging Faceへのログインと条件への同意が必要です。必要メモリ量は量子化ごとのファイルサイズを目安に記載していますが、KVキャッシュ等も必要で、実際に動作するハードウェア条件は未確認です。安全性評価の数値は配布者による報告で、独立再現は確認していません。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/wquguru/status/2126335964608172205"]
fetched_at: "2027-01-02T07:06:02Z"
---

# Qwen3.8-Flash-Next-Uncensored-GGUF

## 出来ること

- 配布者の説明では、Qwen3.8-Flash-NextをabliterationしたモデルのGGUF量子化版で、llama.cpp向けに2-bitから8-bitまで用意されています。ビジョン入力には別のmmprojファイルを使う構成も案内されています。

## 目的・背景

- 配布者は、このモデルを解釈可能性、安全性研究、拒否機構の研究、レッドチーム、堅牢性評価向けとして公開したと説明しています。同時に、安全性調整が大幅に取り除かれており、有害・非倫理的・違法な依頼に応答する可能性があると注意しています。

## 収録ファイル

- 複数の量子化GGUF、ビジョン用mmproj、MTPドラフト等を掲載。モデルカード記載の標準K-quantsはQ2_K約74 GB、Q3_K_M約87 GB、Q4_K_M約110 GB、Q5_K_M約125 GB、Q6_K約168 GB、Q8_0約188 GBです。約48 GBを超えるファイルは分割される場合があり、対象量子化の全パートが必要です。

## 実行条件

- モデルカードによると、qwen4_expアーキテクチャに対応する最近のllama.cppが必要です。配布者は2026-08-27以降のmainlineを対応版として案内し、古い同梱ランタイムでは認識されない場合があるとしています。量子化ファイルの容量に加えてKVキャッシュ等のメモリが必要です。ファイル取得にはHugging Faceへのログインと条件への同意が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載の例: `llama-cli -hf orcarouter/Qwen3.8-Flash-Next-Uncensored-GGUF:Q4_K_M`。Windowsでは`winget install llama.cpp`、macOS/Linuxでは公式インストールスクリプトまたはソースビルドの例があります。ビジョンやMTP等の追加機能は対応するmmproj、モデルファイル、llama.cppビルド条件を確認してください。

## 変更履歴

- 2027-01-02: 初回登録
