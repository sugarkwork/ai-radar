---
name: "Muse Glimmer 1.5 30B ATX GGUF 5.0 bpw（24 GB Flagship）"
genre: "other"
url: "https://huggingface.co/jakeatx/Muse-Glimmer-1.5-30B-ATX-24GB-5.0bpw-GGUF"
model: "jakeatx/Muse-Glimmer-1.5-30B-ATX-24GB-5.0bpw-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "VRAM使用量・速度・品質の数値は配布者が記載したllamAmpere v0.9.4での測定結果であり、独立検証はしていません。配布者はllamAmpere v0.9.4以降、LinuxまたはWindows、CUDA 12.4を条件として記載しています。"
downloads: 1796
likes: 3
created: "2026-12-27"
updated: "2026-12-27"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ai_hakase_/status/2137883303537508676"]
fetched_at: "2026-12-31T23:38:34Z"
---

# Muse Glimmer 1.5 30B ATX GGUF 5.0 bpw（24 GB Flagship）

## 出来ること

- Muse Glimmer 1.5 30Bを5.0 bpwに量子化したGGUFモデルです。モデルカードには、テキスト生成・画像入力の用途表示があります。作者は、同梱のDFlash-2 drafterを使う構成と、24 GB VRAMへの収容を説明しています。

## 目的・背景

- 作者は、この配布物をAmpere（RTX 30シリーズ）向けの24 GB Flagshipとして説明しています。独自のAmpInteger+量子化形式を使うため、標準のllama.cppでは読み込めず、llamAmpere v0.9.4以降が必要と記載されています。

## 収録ファイル

- モデルカード記載の主なファイルは、`Muse-Glimmer-1.5-30B-ATX-AI5-5.0bpw.gguf`（18.44 GiB）、`dflash-Muse-Glimmer-1.5-30B-ATX-2.0bpw.gguf`（746 MiB）、`SHA256SUMS.txt`です。画像入力用のvision projectorは別のCompanionsリポジトリにある任意ファイルとして案内されています。

## 実行条件

- 配布者の記載では、llamAmpere v0.9.4以降、LinuxまたはWindows、CUDA 12.4が必要です。カード名にはRTX 3090／3090 Tiが例示されています。画像入力にはCompanionsリポジトリからvision projectorを追加する手順が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのQuick Start例：
```sh
llama-server \
  -m Muse-Glimmer-1.5-30B-ATX-AI5-5.0bpw.gguf \
  -md dflash-Muse-Glimmer-1.5-30B-ATX-2.0bpw.gguf \
  -c 131072 -ngl 99 --kv-tier auto \
  --port 8080
```
画像を入力する場合は、別リポジトリの`mmproj-Muse-Glimmer-1.5-30B-INT4.gguf`を`--mmproj`で指定する例が掲載されています。

## 変更履歴

- 2027-01-01: 初回登録
