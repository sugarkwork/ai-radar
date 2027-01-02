---
name: "Soma-1X Lite"
genre: "other"
url: "https://huggingface.co/AminiTech/Soma-1X-lite"
model: "AminiTech/Soma-1X-lite"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "性能値はAminiによる報告で、独立実測ではありません。アフリカ諸言語の評価について、モデルカード本文では対象10言語の一覧を確認できません。実利用時の精度や必要な計算資源は環境・入力により異なります。"
downloads: 1718
likes: 54
created: "2026-11-25"
updated: "2026-12-03"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/aiaicreate/status/2126483857650364425"]
fetched_at: "2027-01-02T02:14:20.307023+00:00"
---

# Soma-1X Lite

## 出来ること

- 文書画像から本文、意味ラベル、ページ上の座標、読み順を含む構造化出力を生成する。モデルカードの例では、要素を`<block>`形式で出力し、表はHTML、数式はLaTeXとして扱う。

## 目的・背景

- Aminiが文書解析向けに公開した2Bパラメータの視覚言語モデル。配布元は文書の文字起こし、構造保持、レイアウト理解を用途として説明している。掲載されているベンチマークや内部評価の数値は配布元の報告であり、ここでは独立検証済みとは扱わない。

## 収録ファイル

- Hugging Faceのモデルリポジトリにモデル重みとモデルカードがある。モデルカードは既定の`system_prompt.txt`および`user_prompt.txt`を参照するよう案内している。

## 実行条件

- 公式手順はPyTorch、Transformers、Accelerate、Pillow、PyMuPDF、Hugging Face Hubなどを利用する。TransformersでBF16重みを`device_map="auto"`で読み込む例と、vLLMサーバーの例が掲載されている。配布元はGGUF版についてCPUまたは単一GPUでの実行を説明しているが、元のSafetensors版で必要となる具体的なGPUメモリ量や全環境での動作は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードのTransformers例では、モデルと`AutoProcessor`を読み込み、文書画像と既定プロンプトを入力して生成する。PDFはPyMuPDFでページ画像に変換する手順がある。vLLM例では`vllm serve AminiTech/Soma-1X-lite`でサーバーを起動し、OpenAI互換APIへ画像を含むリクエストを送る。詳細は配布元のモデルカードを参照。

## 変更履歴

- 2027-01-02: 初回登録
