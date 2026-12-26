---
name: "生成AI研究室(212) Plato’s Key 続報——MiniMax H3用 Qwen4-35B-A3B文章エンコーダv5の仕組みと作者検証"
genre: "article"
url: "https://make-profit.net/2026/12/16/genai-lab-212-platos-key-te-pk-minimax-h3-qwen4-35b-a3b-w4a8-v5-joint-te-lora-248mb-forced-qwen-seg-10-layer-ridge-rank-32-text-encoder-45gb-dec-7-qwen3-vl-swap-roles-key-20-6mb-tara-h3-dec-15-apache/"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "配布元モデルカードのQwen4 v5一覧表にはファイルサイズ268 MBとある一方、同カードの詳細説明および記事は248 MBと記載しています。サイズ表記に不一致があります。25秒会話などの結果は作者報告で、独立した実測ではありません。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Phantom_202601/status/2132954376310542644"]
fetched_at: "2026-12-26T07:33:25.298890+00:00"
---

# 生成AI研究室(212) Plato’s Key 続報——MiniMax H3用 Qwen4-35B-A3B文章エンコーダv5の仕組みと作者検証

## テーマ

- MiniMax H3の文章エンコーダをQwen4-35B-A3B W4A8に差し替えるPlato’s Key v5について、別トークナイザへの対応手順と構成を解説する記事。記事によると、キーは文章エンコーダ本体とは別で、ComfyUI-H3-Text-Encoders v0.11.2以降が必要。

## 著者の主張

- 記事が紹介する作者の手順は、Qwen3-VL側のトークン区間をQwen4のトークナイザで区切り直し、Qwen4の10層を連結したRidgeを初期化に使い、層30〜39にRank-32 LoRAを含む構成を共同学習するもの。記事は較正用プロンプト5,963本と、ポルトガル語・英語・スペイン語の会話を含む作者検証を紹介し、15秒の多参照会話および25秒の多ショット会話で確認したと述べる。これらは作者の報告値である。

## 裏取り・注意点

- 配布元のHugging Faceモデルカードにも、forced_qwen_seg、10層の連結、Rank-32 TE-LoRA、ComfyUIでのエンドツーエンド検証が記載されている。公式GitHub READMEは、ComfyUI用の文章エンコーダアダプタと対応ノード、Hugging Face上の事前較正済みキーを案内している。日本語での会話品質は記事中で未検証。モデルカード内でv5のサイズが一覧表268 MB、詳細説明248 MBと食い違うため、サイズは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（2026-12-16公開）、作者のHugging Faceモデルカード、公式GitHub READMEを確認。記事掲載の技術説明・検証結果は作者報告として扱い、独立実測とは区別する。

## 変更履歴

- 2026-12-26: 初回登録
