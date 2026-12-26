---
name: "Qwen4-35B-A3BのGSQ-RCO IQ3_XXS版をRTX 5060 Ti 16GB×2で動かす手順と速度・GPUメモリの比較"
genre: "article"
url: "https://make-profit.net/2026/12/15/genai-lab-203-qwen4-35b-a3b-gsq-rco-iq3-xxs-ista-daslab-on-rtx-5060-ti-16gb-x2-ollama-77-1-to-81-2-tok-s-vs-q4-k-m-44-2-to-72-4-vram-14gb-vs-23gb-3-25-bit-per-weight-per-tensor-precision-n-gram-table/"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "77.1〜81.2 tok/s、GPUメモリ約14GB、ロード13.4秒、2ファイルのSHA-256一致は記事著者の報告で、独立検証は未実施。速度比較は記載された日本語3問の範囲で、記事自身も精度比較ではないとしている。配布元評価の再現、長文・コード・思考あり、16GB GPU 1枚での動作は確認されていない。記事の表示日付には2026-12-20と2026-12-15の両方があるため、公開日は本文中の2026-12-15を採用。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Phantom_202601/status/2132583000852574673"]
fetched_at: "2026-12-26T13:43:43.724610+00:00"
---

# Qwen4-35B-A3BのGSQ-RCO IQ3_XXS版をRTX 5060 Ti 16GB×2で動かす手順と速度・GPUメモリの比較

## テーマ

- ISTA-DASLabのQwen4-35B-A3B GSQ-RCO GGUFのIQ3_XXS版を、RTX 5060 Ti 16GB×2の環境に導入し、Ollamaで動かす手順と、元のQ4_K_M版との速度・GPUメモリ比較を記録した記事。

## 著者の主張

- 著者は、IQ3_XXS版をOllama 0.40に登録し、8Kコンテキスト・思考なし・日本語3問の条件で77.1〜81.2 tok/s、GPUメモリ約14GB、初回ロード13.4秒だったと報告。比較対象のQ4_K_M版については44.2〜72.4 tok/s、約23GB、18.0秒と記載。取得した2ファイルのSHA-256が配布元と一致し、量子化内訳もREADMEの割り当てと一致したと述べる。これらは記事著者による報告値。

## 裏取り・注意点

- ISTA-DASLabのモデルカードで、このリポジトリがQwen4-35B-A3Bの標準GGUF量子化を配布し、IQ3_XXSが3.25 bits/weightであること、テンソルごとに量子化タイプを割り当てる方式、Apache-2.0の記載を確認。速度・VRAM・ロード時間やハッシュ照合は本記事の著者報告であり、第三者による独立測定ではない。記事は3問での比較を精度比較と区別し、配布元評価の再現、長文・コード・思考あり、16GB GPU 1枚での動作を未確認としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（公開日表示: 2026-12-15）: https://make-profit.net/2026/12/15/genai-lab-203-qwen4-35b-a3b-gsq-rco-iq3-xxs-ista-daslab-on-rtx-5060-ti-16gb-x2-ollama-77-1-to-81-2-tok-s-vs-q4-k-m-44-2-to-72-4-vram-14gb-vs-23gb-3-25-bit-per-weight-per-tensor-precision-n-gram-table/
配布元モデルカード: https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF

## 変更履歴

- 2026-12-26: 初回登録
