---
name: "Inside Solar Mini 4.5: Hybrid Attention for Efficient Long-Context Inference"
genre: "article"
url: "https://www.upstage.ai/blog/en/solar-mini-4-5-tech-blog"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "ベンチマークや性能数値は記事著者Upstageによる報告で、ここでは独立に再測定していない。記事中のセットアップ手順についても実用・再現性は未確認。投稿のQwen4-35B-A3Bを3.5GB RAMで動かすという主張はこの記事では検証されていない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2130772108666093667"]
fetched_at: "2026-12-28T08:10:53.444460+00:00"
---

# Inside Solar Mini 4.5: Hybrid Attention for Efficient Long-Context Inference

## テーマ

- Solar Mini 4.5の長文入力処理を支えるSolar Delta Attention (SDA) とSolar Sparse Attention (SSA) の設計、著者側のベンチマーク結果、およびAPI・Hermes Agent・Claude Code・Codexからの利用手順を解説するUpstage公式記事。

## 著者の主張

- Upstageは、SDAで線形Attentionのdecay gateをグループ共有してGEMMとして処理し、SSAでsoftmax Attentionが参照する過去トークンを選択すると説明。著者側のテストでは、8K文脈のAttention層でSDAがKDA公開カーネルの約3倍、1Mトークン学習でSSAが約2.7倍高速、1M入力のTTFTが約42%減少したとしている。Solar Mini 4.5は34B総パラメータ・トークン当たり3B活性化で、記事掲載の比較では3D Code Bench 43.6、Bench CAD (Edit) 86.0。記事はAPI呼び出し、Hermes Agent、Claude Code、Codexの設定例も記載する。

## 裏取り・注意点

- SDA/SSAの説明と数値、ベンチマークは記事著者Upstageの記述・実験報告として扱う。独立した再測定や手順の実行確認はしていない。記事の主題はSolar Mini 4.5のAttention設計であり、投稿にあるLookAtMyQuantによるQwen4-35B-A3Bの3.5GB RAM実行や、その性能数値を裏付ける資料ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Upstage公式記事](https://www.upstage.ai/blog/en/solar-mini-4-5-tech-blog)

## 変更履歴

- 2026-12-28: 初回登録
