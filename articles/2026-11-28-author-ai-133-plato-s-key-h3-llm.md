---
name: "生成AI研究室(133) Plato’s Key——H3の文章エンコーダを学習なしの線形アダプタで小さなLLMに差し替える"
genre: "article"
url: "https://make-profit.net/2026/11/28/genai-lab-133-platos-key-minimax-h3-text-encoder-swap-zero-training-ridge-adapter-qwen3-5-0-8b-9b-qwen3-8-27b-gemma-4-inkling-2-mini-cos-93-pk-lora-97-9-comfyui-h3-text-encoders-te-pk-16gb-nov-26-2026/"
published: "2026-11-28"
flags: ["unverified"]
risk_notes: "記事内でGitHubリポジトリのLICENSEはGPL-3.0、READMEとHugging FaceモデルカードはApache 2.0と記載が食い違うと報告されている。記事の一致度などの数値は作者公開値で、独立実測ではない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Phantom_202601/status/2126465718539731032"]
fetched_at: "2027-01-02T01:41:31.208971+00:00"
---

# 生成AI研究室(133) Plato’s Key——H3の文章エンコーダを学習なしの線形アダプタで小さなLLMに差し替える

## テーマ

- MiniMax H3の文章エンコーダを、線形アダプタ（記事中の呼称は「鍵」）を使って小型LLMに置き換える方式「Plato’s Key」の解説。アダプタ方式の違い、作者公開の一致度、ComfyUIでの適用方法と未確認事項を紹介する。

## 著者の主張

- 記事によると、Qwen系の同じトークナイザを使う場合は、閉形式のリッジ回帰で小型LLMの中間表現をH3側の表現へ写すアダプタを作成でき、学習なしの方式としてQwen3.5 9Bの一致度は93.05%とされる。トークナイザが異なるモデル向けには、文字の重なりで対応づける方式や、Qwenの区切りを使いrank32 LoRAを加えた方式も説明されている。適用手順として、ComfyUIの標準Load CLIPで小型LLMを読み込み、「Plato's Key Patch CLIP」を通してからMiniMax H3のReference to VideoまたはImage to Videoへ接続し、強度1.0・pooledには適用しない設定を挙げる。これらの数値と効果は記事が作者公開値として紹介した内容で、独立実測ではない。

## 裏取り・注意点

- 記事はGitHub README、技術ノート、ノード実装、Hugging Faceモデルカードを参照元として挙げているが、記事上では筆者自身が未検証としている。生成時間やVRAMの実測値、参照画像を使う場合の挙動は記事で確認できない。また、Qwen3.5 9Bの一致度についてREADME記載の93.05%と作者のX投稿記載の96.26%に差があると記事は報告している。LICENSE表記の不一致も記事内で指摘されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（公開日表示および技術解説）：https://make-profit.net/2026/11/28/genai-lab-133-platos-key-minimax-h3-text-encoder-swap-zero-training-ridge-adapter-qwen3-5-0-8b-9b-qwen3-8-27b-gemma-4-inkling-2-mini-cos-93-pk-lora-97-9-comfyui-h3-text-encoders-te-pk-16gb-nov-26-2026/ 。記事が参考資料として挙げるもの：alisson-anjos/ComfyUI-H3-Text-EncodersのREADME・技術ノート等、Alissonerdx/TE-PK-Minimax-H3のモデルカード。

## 変更履歴

- 2027-01-02: 初回登録
