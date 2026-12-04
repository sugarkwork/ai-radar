---
name: "Evolving Infra: Agent-Adaptive LLM Serving at Scale"
genre: "article"
url: "https://arxiv.org/abs/2611.12304"
published: "2026-11-09"
flags: ["unverified"]
risk_notes: "性能値は著者らが最大256基のGB300 GPUを用いた評価で報告した結果であり、他の構成や負荷で同じ改善が得られることは確認していない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/NFT_Chen/status/2120435359519784989"]
fetched_at: "2026-12-02T05:43:31.572557+00:00"
---

# Evolving Infra: Agent-Adaptive LLM Serving at Scale

## テーマ

- 動的なエージェント負荷に応じて計算資源の割り当てとKVキャッシュ管理を調整するLLMサービング基盤 Evolving Infra を提案する論文。

## 著者の主張

- 論文要旨によると、システムは計算資源の割り当てとKVキャッシュ管理を分離し、オンラインプランナーでprefill/decodeの構成を負荷に合わせ、エージェントのコンテキスト管理情報をKVの転送・削除に利用する。著者らは、GLM-5.2とKimi K2.6を用い、コーディング・数学・コンピュータ操作タスクで最大256基のGB300 GPUにおいて、NVIDIA Dynamo比で平均エンドツーエンド要求遅延を最大4.1倍、P95の初回トークン時間（TTFT）を最大14倍改善したと報告している。

## 裏取り・注意点

- 確認したarXiv要旨は方式の概要と評価条件、比較対象、最大改善値を記載している。数値は著者らの論文内評価であり、この候補の確認では独立再現していない。評価の具体的な構成・条件は論文本文を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2611.12304

## 変更履歴

- 2026-12-04: 初回登録
