---
name: "Mooncake: A KVCache-centric Disaggregated Architecture for LLM Serving"
genre: "article"
url: "https://arxiv.org/abs/2407.00079"
published: "2024-06-24"
flags: ["unverified"]
risk_notes: "unverified。論文の性能評価は、実際のユーザー内容を含まない実トラフィックのリプレイとLLaMA2-70B相当のダミーモデルを使ったものと著者が説明している。数値は著者らの報告であり、実環境での効果や再現性は独立に確認していない。"
type: "article"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/GonnabeNikhil/status/2132083480960118906"]
fetched_at: "2026-12-14T07:40:54.960900+00:00"
---

# Mooncake: A KVCache-centric Disaggregated Architecture for LLM Serving

## テーマ

- LLM推論サービングで、prefillとdecodeを別の計算資源プールに分け、KVCacheを中心に要求とキャッシュをスケジューリングするMooncakeの設計を解説する論文。

## 著者の主張

- 著者らは、KVCacheの再利用、prefill/decode間のキャッシュ転送、継続的バッチ処理、負荷予測に基づく早期拒否を組み合わせる構成を提示している。論文では、要求ごとにprefillノードとdecodeノードを選び、再利用可能なprefix cacheを読み込み、prefillで生成したKVCacheをdecode側へ非同期転送し、decodeのバッチに加える処理を説明する。性能向上の数値は著者らの評価結果として報告されている。

## 裏取り・注意点

- arXiv掲載の論文本文で設計・処理手順と評価条件を確認。著者らによれば評価には実トラフィックのリプレイを使うが、モデルはLLaMA2-70Bと同じ構造のダミーモデルで、トレースに実際のユーザー内容は含まれない。報告された性能値を独立実測や別環境での再現結果として扱わないこと。実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Mooncake論文（arXiv:2407.00079）。公開日と論文本文をarXivで確認。

## 変更履歴

- 2026-12-14: 初回登録
