---
name: "Inkling-2-Miniとllama.cppの動作経験・設定共有"
genre: "model-serving"
url: "https://reddit.com/r/LocalLLaMA/comments/1y1rqz2/inkling2mini_and_llamacpp_experience"
published: "2026-11-21"
flags: ["unverified"]
risk_notes: "本文の速度・動作報告は各投稿者の自己申告で、独立した実測ではありません。Unsloth作者が案内した特定の問題は、関連PRが2026-11-21に公式リポジトリへmergeされたことを確認しました。現在の各ビルドや環境での再現性は未確認です。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2124610135888708051"]
fetched_at: "2026-12-27T04:35:22.264604+00:00"
---

# Inkling-2-Miniとllama.cppの動作経験・設定共有

## テーマ

- Inkling-2-MiniのGGUFをllama.cppで動かした投稿者の経験と、コメント欄で共有された回避策。

## 著者の主張

- 投稿者はUnslothのUD-Q8_K_XL GGUFが当時のllama.cpp最新ソースビルドで動かず、Mainline_Support版では文字化けしたと報告。ggml-org版Q8_0は動いたものの、投稿者のR9700環境では1枚のGPUだけで約30 tok/sだったと述べています。Unsloth作者は、NVFP4 scaleのdequantization問題を説明し、修正前の回避策として同社のllama.cpp prebuiltを案内しました。これらは投稿者・コメント者の報告であり、独立検証済みの性能値ではありません。

## 裏取り・注意点

- llama.cppの公式PR #32704はInklingのloop slotsにscaleを反映する修正として2026-11-21にmerge済みです。投稿中の不具合・回避策は当時の状態を示すため、現在のビルドにそのまま当てはまるとは限りません。投稿本文にはビルド番号、起動コマンド、各環境の詳細が揃っておらず、速度や再現性は確認できていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Reddit投稿とコメント](https://www.reddit.com/r/LocalLLaMA/comments/1y1rqz2/inkling2mini_and_llamacpp_experience/) · [llama.cpp公式PR #32704](https://github.com/ggml-org/llama.cpp/pull/32704) · [Unsloth llama.cpp prebuiltのリリース](https://github.com/unslothai/llama.cpp/releases/tag/b12588-mix-c0c3de8)

## 変更履歴

- 2026-12-27: 初回登録
