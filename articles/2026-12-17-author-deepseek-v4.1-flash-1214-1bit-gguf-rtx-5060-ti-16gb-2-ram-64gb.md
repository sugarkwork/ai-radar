---
name: "DeepSeek-V4.1-Flash-1214の1bit GGUFをRTX 5060 Ti 16GB×2・RAM 64GBで動かした記録"
genre: "model-serving"
url: "https://make-profit.net/2026/12/17/genai-lab-220-deepseek-v4-1-flash-1214-on-home-pc-rtx-5060-ti-16gb-x2-ram-64gb-unsloth-ud-iq1-s-217gb-llama-cpp-b13344-fit-on-4-95-to-6-60-tok-s-prompt-22-tok-s-engram-table-103gb-read-from-nvme-gpu-1/"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/Phantom_202601/status/2133325898510467080"]
fetched_at: "2026-12-25T09:25:55.953673+00:00"
---

# DeepSeek-V4.1-Flash-1214の1bit GGUFをRTX 5060 Ti 16GB×2・RAM 64GBで動かした記録

## テーマ

- DeepSeek-V4.1-Flash-1214のUnsloth UD-IQ1_S GGUFを、Windows 11、RTX 5060 Ti 16GB×2、RAM 64GBのPCでllama.cppを使って動かした著者の記録。

## 著者の主張

- 著者は、5分割で計217GBのモデルをllama.cpp b13344の自動配置（--fit）で起動し、生成速度4.95〜6.60トークン/秒、起動約1.3〜1.4分を得たと報告。GPU各約14GBを使用し、RAMの空きは約0.7GB。Engram表103GBをSSDから読み、重みもメモリに収まらない分をSSDから読みながら動かしたとしている。配布元の--override-tensor指定と--fitが衝突したため、手動指定を外して起動できたという。

## 裏取り・注意点

- 記事には構成、手順上のつまずき、著者の測定条件が記載されている。生成速度は短い質問など計4回の著者報告で、記事自身も厳密なベンチマークではないとしている。公式Unslothのモデルカードはllama.cppでの利用手順を掲載し、最小1bit版に64GB以上のRAMを案内している。記事にある速度・起動結果・回避手順の再現性は独立確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事：https://make-profit.net/2026/12/17/genai-lab-220-deepseek-v4-1-flash-1214-on-home-pc-rtx-5060-ti-16gb-x2-ram-64gb-unsloth-ud-iq1-s-217gb-llama-cpp-b13344-fit-on-4-95-to-6-60-tok-s-prompt-22-tok-s-engram-table-103gb-read-from-nvme-gpu-1/

Unsloth公式モデルカード：https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF

## 変更履歴

- 2026-12-25: 初回登録
