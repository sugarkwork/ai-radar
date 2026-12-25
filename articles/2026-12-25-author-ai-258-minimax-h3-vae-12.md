---
name: "生成AI研究室(258) MiniMax H3 の VAE 12 種類の使い分け"
genre: "video-gen"
url: "https://x.com/Phantom_202601/status/2136261500029522226"
published: "2026-12-25"
flags: ["unverified"]
risk_notes: "unverified。速度・画質・VRAM の数値は記事が引用する作者や第三者の計測で、条件が異なる比較もある。各環境での実用性と再現性は未確認。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Phantom_202601/status/2136261500029522226"]
fetched_at: "2026-12-25T01:17:24.385289+00:00"
---

# 生成AI研究室(258) MiniMax H3 の VAE 12 種類の使い分け

## テーマ

- MiniMax H3 の VAE を速度、VRAM、画質、用途で比較。純正 INT8、Sol-H3-VAE、CrispVAE、LightVAE、H3-VAE-MT などの選び方を整理している。

## 著者の主張

- 著者は普段使いに純正 INT8、少ステップでの大量生成に Sol INT8、肌や布の質感重視に CrispVAE を候補として挙げる。同じ latent を保存し、純正 FP16、純正 INT8、候補 VAE の順で復元して顔・平坦な面・細かい模様を比較する手順を紹介。CrispVAE は専用ローダーを使い、参照入力側と最終復元側の VAE を分けるよう説明している。

## 裏取り・注意点

- 記事は RTX 5060 Ti・1344×768・192 フレームでの第三者比較として、純正 FP16 74.0 秒、純正 INT8 27.6 秒、LynnReal INT8 20.2 秒、Sol 元ファイル 21.8 秒、LightVAE INT8 10.0 秒を掲載。Sol は INT8 版ではない。数値は独立実測していない。復元時間の短縮と生成全体の短縮は区別が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Phantom、2026-12-25 公開。https://make-profit.net/2026/12/25/genai-lab-258-minimax-h3-vae-list-12-variants-which-to-use-int8-sol-h3-vae-crispvae-lightvae-lynnreal-seamless-anime-h3-vae-mt-x2-detail-taeh3-pixelhead-rtx-5060-ti-dec-2026/ 。記事内に ComfyUI 公式ブログ、配布元、比較記事への参照がある。

## 変更履歴

- 2026-12-25: 初回登録
