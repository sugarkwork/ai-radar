---
name: "Clover-35B-A3B-Preview-GGUF"
genre: "model-serving"
url: "https://huggingface.co/Diffuspace/Clover-35B-A3B-Preview-GGUF"
model: "Diffuspace/Clover-35B-A3B-Preview-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿の8K時メモリ推算は配布元の記載ではなく、実際の必要量は実行設定や環境で変わる。73.6 tok/sは配布元ブログがStrata forkでの結果として紹介した値で、32GB機での実測とは確認できない。投稿記載の12月25日発表日も一次資料では確認できなかった。"
downloads: 15739
likes: 55
created: "2026-10-29"
updated: "2026-12-16"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2136637527717020135"]
fetched_at: "2027-01-02T00:26:59.811020+00:00"
---

# Clover-35B-A3B-Preview-GGUF

## 出来ること

- Clover-35B-A3B-PreviewのGGUF量子化版をローカル推論に利用できる。公式モデルカードによると、35BパラメータのMoEで、トークンあたり約3Bを活性化し、block diffusionと最大131,072トークンのコンテキストに対応する。公式の8-bit・4-bit版では単一モデルを使うself-speculative decodingに対応し、別のdraft modelは不要。

## 目的・背景

- DiffuSpaceが公開するCloverモデルを、llama.cpp連携を通じてローカル環境で利用するためのGGUF配布。モデルカードは、量子化や推論設定によって品質と速度が変わり得るとしている。

## 収録ファイル

- Q8_0（35.26 GiB）、Q4_K_M（21.42 GiB）、Q4_0（18.24 GiB）のGGUFファイル、README、LICENSE、ATTRIBUTIONS.md、SHA256SUMS。

## 実行条件

- 公式モデルカードの利用例はllama.cpp連携を使用する。Q4_K_Mを含む各ファイルについて、モデルファイルの大きさだけで推論に必要な総メモリは確定しない。GPU全層オフロードには選択したモデルとコンテキストに十分なVRAMが必要で、コンテキストやバッチサイズも用途に合わせる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの例（macOS、Linux）：`curl -LsSf https://llama.app/install.sh | sh` の後、`llama serve -hf Diffuspace/Clover-35B-A3B-Preview-GGUF:Q4_K_M` を実行してローカルのOpenAI互換サーバーを起動する。長い入力では、実行例のプロンプトが収まるようバッチサイズを調整する。

## 変更履歴

- 2027-01-02: 初回登録
