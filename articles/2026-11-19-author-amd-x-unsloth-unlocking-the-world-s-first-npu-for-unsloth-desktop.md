---
name: "AMD x Unsloth: Unlocking the World's First NPU for Unsloth Desktop"
genre: "model-serving"
url: "https://www.amd.com/en/blogs/2026/unlocking-the-amd-ryzen-ai-npu-for-unsloth-desktop.html"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "GPU比2〜4倍のエネルギー効率はUnslothの説明であり、比較機種・測定条件は確認できない。Linux対応とQ4NXの詳細はUnsloth公式ガイドに基づく。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mapte_fireball/status/2123558027550916796"]
fetched_at: "2026-12-25T06:57:06.817962+00:00"
---

# AMD x Unsloth: Unlocking the World's First NPU for Unsloth Desktop

## テーマ

- AMD XDNA 2 NPUを使い、Unsloth DesktopでローカルLLM推論を行う手順。Model HubでNPUを選択し、Enable NPUを押してモデルを取得する。New ChatのNPU欄からコンテキスト長を選んでロードする。

## 著者の主張

- AMDの著者Syed Muhammad Usman Pirzadaは、LemonadeとFastFlowLMがNPU推論を担い、OpenAI互換APIを通じて対応アプリから利用できると説明する。Qwen3.6 35B A3Bのフルコンテキストには約28GBのNPU利用可能メモリが必要で、Windowsの標準共有割当ではシステムRAM 64GBが必要としている。

## 裏取り・注意点

- AMD記事はWindows版の手順を掲載。Unsloth公式ガイドはRyzen AI 300、AI Max、AI 400のXDNA 2搭載機とWindows 11/Linux x64を挙げる。Linuxではamdxdna対応カーネルまたはDKMS、更新済みファームウェア、無制限のmemlockが必要とする。Q4NXは4bit形式で、任意のGGUFは直接実行できない。独自変換モデルの直接ロードについてはガイド内の説明に不整合がある。NPUは推論用で、学習対応は確認できない。実機での再現性は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- AMD公式記事 https://www.amd.com/en/blogs/2026/unlocking-the-amd-ryzen-ai-npu-for-unsloth-desktop.html
Unsloth公式ガイド https://unsloth.ai/docs/get-started/install/amd/amd-npu

## 変更履歴

- 2026-12-25: 初回登録
