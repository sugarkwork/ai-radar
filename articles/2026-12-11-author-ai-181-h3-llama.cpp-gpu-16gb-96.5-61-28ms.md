---
name: "生成AI研究室(181) H3の文章エンコードをllama.cppでGPUに——16GBで96.5秒→61秒、キャッシュ命中28ms"
genre: "article"
url: "https://make-profit.net/2026/12/11/genai-lab-181-h3-cliploadergpu-minimax-h3-qwen3-vl-32b-text-encoder-on-gpu-via-llama-cpp-gguf-q4-k-m-30-layers-amd-rx-9060-xt-16gb-rocm-96-5s-to-61s-cache-hit-28ms-why-loading-32b-on-gpu-is-slower-pci/"
published: "2026-12-11"
flags: ["unverified"]
risk_notes: "記事に記載された性能値、比較、品質評価は作者報告で、独立した再現確認はない。記事は12/11時点のREADMEに基づくとするが、今回そのリポジトリREADMEを独立に確認していない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2131151276385903035"]
fetched_at: "2026-12-27T22:57:15.817673+00:00"
---

# 生成AI研究室(181) H3の文章エンコードをllama.cppでGPUに——16GBで96.5秒→61秒、キャッシュ命中28ms

## テーマ

- MiniMax H3の文章エンコーダをComfyUIで処理する際、llama.cppとGGUFを使ってGPU実行し、入力に基づくキャッシュも利用するノードについて、構成、設定、作者報告の性能比較と制約を解説する記事。

## 著者の主張

- 記事によると、H3_ClipLoaderGPUはQwen3-VL 32Bの文章エンコード部分をllama.cpp＋GGUF（Q4_K_M、GPUに30層）で実行する。作者環境としてAMD RX 9060 XT 16GB、ROCm 7.16、ComfyUI 0.48.0を記載し、エンコード初回96.5秒から61秒、同じ入力のキャッシュ命中時28ms、158フレーム・1152×640の1段全体で681.4秒から404.7秒になったと報告している。キャッシュがない場合は視覚塔、語彙参照、連結、M-RoPE、llama.cpp、尺度補正の順に処理し、結果を保存する説明。作者はint4モデルの全量GPU常駐、解放を伴う実行、部分オフロード、DisTorch2の4経路も比較し、いずれもCPU基準より遅かったとする。ngl、deep、precheck、strictなどの設定も紹介。

## 裏取り・注意点

- 記事本文には具体的な処理手順と設定項目があり、記事自体を手順・知見の出典として扱える。性能値、PCIe転送を遅延原因とする説明、cos類似度や生成結果の評価はいずれも記事が伝える作者報告で、今回独立に再測定していない。記事はdeepstack非対応と出力の行ごとの大きさに関する制約を記載し、NVIDIAでの動作は未実測としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（2026-12-11公開）。記事はzzidcn/H3_ClipLoaderGPUのREADME（12/11時点）を参照したと記載。この記事の処理手順・作者報告の出典として使用。

## 変更履歴

- 2026-12-27: 初回登録
