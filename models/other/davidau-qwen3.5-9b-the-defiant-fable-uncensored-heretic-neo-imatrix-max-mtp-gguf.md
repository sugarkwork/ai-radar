---
name: "Qwen3.5-9B The Defiant Fable Uncensored Heretic NEO IMATRIX MAX MTP GGUF"
genre: "other"
url: "https://huggingface.co/DavidAU/Qwen3.5-9B-The-Defiant-Fable-Uncensored-Heretic-NEO-IMATRIX-MAX-MTP-GGUF"
model: "DavidAU/Qwen3.5-9B-The-Defiant-Fable-Uncensored-Heretic-NEO-IMATRIX-MAX-MTP-GGUF"
license: "apache-2.0"
downloads: 1934702
likes: 1967
created: "2026-07-19"
updated: "2026-12-08"
flags: ["unverified"]
risk_notes: "ベンチマーク、量子化による精度・速度、応答性に関する説明は作者の報告で、独立検証は確認していません。速度はGPU、アプリ、OS、ハードウェアによって変わるとモデルカードに記載されています。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2121315359525617857"]
fetched_at: "2026-12-15T07:11:51Z"
---

# Qwen3.5-9B The Defiant Fable Uncensored Heretic NEO IMATRIX MAX MTP GGUF

## 出来ること

- GGUF形式のQwen3.5-9B派生モデル。モデルカードは画像入力に対応すると説明し、画像利用にはGGUFと同じフォルダにmmprojファイルを1つ置くよう案内しています。ベンチマークや量子化版の性能は作者による報告です。

## 目的・背景

- モデルカードによると、作者とNightmediaがローカル環境で複数段階のファインチューニングとモデルマージを行い、一般能力と指示追従性の向上を目指したモデルです。

## 収録ファイル

- RegularおよびMTPのGGUF量子化ファイルを掲載。画像入力には別途mmprojファイルが必要とモデルカードに記載されています。ファイル一覧・サイズはFilesタブで確認してください。

## 実行条件

- モデルカードはllama.cppのmacOS/Linux向けインストール、Windows向けWinGet導入、またはソースビルドを案内しています。Q4_K_Mを指定した実行例があります。メモリや最低ハードウェア要件は確認できませんでした。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載のllama.cpp手順: macOS/Linuxでは `curl -LsSf https://llama.app/install.sh | sh`、Windowsでは `winget install llama.cpp`。続けて `llama serve -hf DavidAU/Qwen3.5-9B-The-Defiant-Fable-Uncensored-Heretic-NEO-IMATRIX-MAX-MTP-GGUF:Q4_K_M` でローカル互換サーバーを起動するか、`llama cli -hf DavidAU/Qwen3.5-9B-The-Defiant-Fable-Uncensored-Heretic-NEO-IMATRIX-MAX-MTP-GGUF:Q4_K_M` でCLI実行します。作者はMTP版の設定としてtemperature 1以下、repetition penalty 1を提案しています。掲載された手順・設定であり、実行確認はしていません。

## 変更履歴

- 2026-12-15: 初回登録
