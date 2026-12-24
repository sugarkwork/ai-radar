---
name: "BAD-VA: Bi-level Alignment Disruption Visual Attack for Multimodal Retrieval Augmented Generation"
genre: "article"
url: "https://arxiv.org/abs/2511.15435"
published: "2025-11-19"
flags: ["unverified"]
risk_notes: "2つのベンチマークデータセットと4種類の検索器で有効性・汎用性を示したという記述は著者らの報告。独立した再現確認はしていない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136156223535784238"]
fetched_at: "2026-12-24T18:47:44.856716+00:00"
---

# BAD-VA: Bi-level Alignment Disruption Visual Attack for Multimodal Retrieval Augmented Generation

## テーマ

- Multimodal Retrieval-Augmented Generation（MRAG）を使う視覚質問応答システムに対し、ユーザーの画像に埋め込んだ敵対的摂動で検索結果を誤らせる攻撃手法 BAD-VA を扱う論文。

## 著者の主張

- 著者らは、画像とテキストのクロスモーダル整合性、および検索段階のマルチモーダル意味整合性を、カリキュラムに着想を得た最適化で同時に崩す手法を提案している。検索向け最適化では合成質問を代理クエリとして使い、元のユーザーのテキストクエリを変更せずに検索を誤誘導すると説明。2つのベンチマークデータセットと4種類の検索器で有効性・汎用性を評価したと報告している。

## 裏取り・注意点

- 手法と評価結果は論文著者による報告であり、独立した再現確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ（抄録、投稿履歴）。

## 変更履歴

- 2026-12-24: 初回登録
