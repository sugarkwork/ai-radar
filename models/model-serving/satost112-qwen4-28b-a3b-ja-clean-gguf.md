---
name: "Qwen4-28B-A3B-ja-clean-GGUF"
genre: "model-serving"
url: "https://huggingface.co/satost112/Qwen4-28B-A3B-ja-clean-GGUF"
model: "satost112/Qwen4-28B-A3B-ja-clean-GGUF"
license: "apache-2.0"
downloads: 11186
likes: 1
created: "2026-12-10"
updated: "2026-12-11"
flags: ["unverified"]
risk_notes: "評価値およびGPUメモリ使用量は配布者の報告で、独立検証はしていない。レポートのメモリ値はNVIDIA H200上の計測値として記載されている。16GB機での実際の動作はハードウェアや設定に依存する。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/genki_st2/status/2131573000923447791"]
fetched_at: "2026-12-15T06:52:41Z"
---

# Qwen4-28B-A3B-ja-clean-GGUF

## 出来ること

- Qwen4-35B-A3Bを基盤とし、各層のMoE専門家を256から192へ圧縮した28B系モデルを、日本語コーパスのimatrixで較正・量子化したllama.cpp向けGGUFモデル。モデルカードは日本語への他言語混入を抑える設計と説明している。配布者の技術レポートでは、28B GGUF IQ4_XSについて簡体字混入0/300、外国語翻訳27/27と報告されている。これらは配布者による評価値で、独立実測ではない。

## 目的・背景

- 投稿者は、手元のPCやMacで利用できる軽量版として公開したと説明。技術レポートは、16GB GPUでの利用を想定したモデル圧縮と量子化の設計・評価を記録している。

## 収録ファイル

- モデルカードは単一ファイルGGUFとして案内し、IQ4_XS・IQ3_M等の量子化版を挙げている。カード記載の起動例はQ4_K_Mを指定している。各ファイルのサイズや構成はモデルページのファイル一覧を参照。

## 実行条件

- モデルカードはllama.cppを使う例を掲載し、16GB GPU向けIQ4_XSの起動例では--lazy-mode on、-ngl 99、コンテキスト長16384、q8_0 KVキャッシュ等を指定している。配布者のレポートはH200上の16,384トークン条件でIQ4_XSのGPUメモリ使用量を15,269 MiBと報告している。実際の動作条件・必要メモリは環境により異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのllama.cpp例: llama-server -m Qwen4-28B-A3B-ja-clean-IQ4_XS.gguf --port 8000 --lazy-mode on -ot "token_embd\\.weight=CPU" -ngl 99 -c 16384 -ctk q8_0 -ctv q8_0 -np 1 -fa on --reasoning off --chat-template-kwargs '{"enable_thinking":false,"reasoning_effort":"off"}'。カードにはllama.cppの導入例と、Hugging FaceからQ4_K_Mを指定して実行する例も掲載されている。

## 変更履歴

- 2026-12-15: 初回登録
