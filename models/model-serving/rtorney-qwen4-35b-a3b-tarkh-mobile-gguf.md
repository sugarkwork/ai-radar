---
name: "Qwen4-35B-A3B-Tarkh-Mobile-GGUF"
genre: "model-serving"
url: "https://huggingface.co/RTorney/Qwen4-35B-A3B-Tarkh-Mobile-GGUF"
model: "RTorney/Qwen4-35B-A3B-Tarkh-Mobile-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿の「RTX 4060 Ti 8GBで74.2 tok/s」「llama.cpp比2.6倍」「精度損失なし」は、このモデルカードの記載では確認できない。カード記載のTarkh v1.3.1 GGUFはlegacy版で、カードは新規導入にはv2.1の.native形式を案内している。投稿のAtomic Chat手順や8GB GPUでの適合性は本モデルカードから確認できない。"
downloads: 82321
likes: 13
created: "2026-12-04"
updated: "2026-12-14"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2130047996608081932"]
fetched_at: "2026-12-15T07:36:47Z"
---

# Qwen4-35B-A3B-Tarkh-Mobile-GGUF

## 出来ること

- 配布者のモデルカードは、Qwen4-35B-A3B由来のモバイル向けGGUFと補助ファイルを掲載し、llama.cpp、Ollama、Tarkhなどでの利用例を示している。モデルカードにはGalaxy S24 UltraやRaspberry Pi 5での速度・メモリ値も記載されているが、配布者による報告であり、ここでは独立検証値として扱わない。

## 目的・背景

- 配布者は、Qwen4-35B-A3Bを12–16 GB Android端末や16 GB Raspberry Pi 5で動かすためのモデル群として説明している。カードは掲載GGUFをTarkh v1.3.1のlegacyファイルと位置づけ、新規導入にはTarkh v2.1の.nativeモデルを案内している。

## 収録ファイル

- モデルカードの一覧には、量子化GGUFモデル、MTP drafter、DFlash2用pack、Vision用mmprojなどがある。例として96E-TurboのGGUF、245.7 MiBのMTP drafter、212 MiBのDFlash2 packを記載。掲載ファイルの組み合わせや端末により必要容量・機能は異なる。

## 実行条件

- カード記載のQuickstart例ではAndroid端末にTarkh v1.3.1 ARM64 APKを導入し、指定されたGGUFとMTP drafterを `/Android/media/dev.quanta.quanta_app/models/` に置いてRescanする。CLI例はGalaxy S24 Ultra 12 GBまたはRaspberry Pi 5 16 GB向け。必要なメモリ、対応形式、オプションは選ぶモデルと実行環境で異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cpp利用例として、macOS/Linuxでは `curl -LsSf https://llama.app/install.sh | sh`、Windowsでは `winget install llama.cpp` の後、`llama serve -hf RTorney/Qwen4-35B-A3B-Tarkh-Mobile-GGUF:BF16` でローカルOpenAI互換サーバーを起動する手順がモデルカードにある。AndroidのTarkh Quickstart例は、指定APKとGGUF・drafterをダウンロードしてmodelsフォルダに置き、アプリでRescanする流れ。これらはカード記載の手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-15: 初回登録
