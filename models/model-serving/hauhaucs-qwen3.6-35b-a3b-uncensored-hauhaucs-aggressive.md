---
name: "Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive"
genre: "model-serving"
url: "https://huggingface.co/HauhauCS/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive"
model: "HauhauCS/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive"
license: "apache-2.0"
downloads: 1627360
likes: 4235
created: "2026-04-17"
updated: "2026-04-17"
flags: ["unverified"]
risk_notes: "作者のモデルカードにはGGUFファイルサイズ（Q4_K_Mは約21GB）と実行例が記載されているが、投稿にある16GB/24GB VRAMでの実動作や速度は確認されていない。メモリ使用量はコンテキスト長、オフロード設定などで変わる。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/mingzi206/status/2120436807158649016"]
fetched_at: "2026-12-15T08:06:21Z"
---

# Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive

## 出来ること

- HauhauCSのモデルカードでは、35B総パラメータ・約3B活性化のMoEモデルとして説明され、テキスト・画像・動画を扱うネイティブなマルチモーダル対応が記載されています。作者は「uncensored」とし、拒否を抑えたAggressive版と説明しています。これは作者の説明であり、独立した性能・拒否率の測定結果ではありません。画像入力にはメインGGUFに加えてmmprojファイルが必要とされています。

## 目的・背景

- モデルカードは、Qwen/Qwen3.6-35B-A3Bをベースとし、データセットや能力を変更せず拒否を取り除いたものと作者が説明しています。投稿者はVRAM容量別の量子化選択・実行目安を紹介していますが、そのハードウェア別の動作は確認されていません。

## 収録ファイル

- 公式モデルカードの配布一覧には複数のGGUF量子化ファイルと画像用mmprojが掲載されています。Q4_K_Mは約21GB、IQ4_XSは約19GB、IQ3_Mは約15GBと記載されています。モデルカードは全量子化にimportance matrix（imatrix）を使ったと説明しています。

## 実行条件

- モデルカード記載の実行例はllama.cppを使用し、チャットテンプレート処理に--jinja、コンテキスト長に-c 131072を指定しています。作者はthinking機能を保つため少なくとも128Kのコンテキストを推奨し、画像対応にはmmprojが必要としています。必要VRAMは実行設定やコンテキスト長によって変わり、投稿のGPU別目安は実機検証されていません。

対応言語: Hugging FaceのモデルページのタグにはEnglish、Chinese、multilingualとある。対応する自然言語の範囲・条件はモデルカードで具体的に説明されていない。（出典: https://huggingface.co/HauhauCS/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードはllama.cppで、例として `llama-cli -m Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive-Q4_K_P.gguf --mmproj mmproj-Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive-f16.gguf --jinja -c 131072 -ngl 99` を示しています。またWindowsでは `winget install llama.cpp` の後、`llama cli -hf HauhauCS/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive:Q4_K_M` を実行する手順が記載されています。記載された手順の動作はここでは検証していません。

## 変更履歴

- 2026-12-15: 初回登録
