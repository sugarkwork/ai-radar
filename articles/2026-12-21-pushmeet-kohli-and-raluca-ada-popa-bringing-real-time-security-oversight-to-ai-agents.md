---
name: "Bringing real-time security oversight to AI agents"
genre: "article"
url: "https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/"
published: "2026-12-21"
author: "Pushmeet Kohli and Raluca Ada Popa"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2135593518160834765"]
fetched_at: "2026-12-23T08:18:51.432348+00:00"
---

# Bringing real-time security oversight to AI agents

## テーマ

- 自律型コーディングエージェントの操作を実行前に検査する設計。固定ルールで判断できる操作はコードで処理し、曖昧な判断に限ってLLMを利用する。白書ではセッションをまたがない状態管理と、操作間のデータの由来の追跡も説明している。

## 著者の主張

- 著者らによると、操作を許可・承認待ち・拒否に振り分ける監視により、AIのみの監視との対抗テストで攻撃成功頻度が約4分の1になった。Gray SwanのGemini 3.8 Flash評価では既存対策との併用で成功したプロンプトインジェクションが約3分の1になった。Google社内の実運用では約99％の操作が中断されずに通過したと報告している。AntigravityのAutoモードとGeminiアプリのコード実行では段階的な提供開始を述べている。

## 裏取り・注意点

- 公式記事の公開日は12月21日。元投稿の22日夜という記述は記事の公開日としては採用しない。白書ではGray Swanの成功率は既存対策のみ0.999％、監視追加後0.445％と記載されており、記事の『約3分の1』とは一致しないため、倍率は確定値として扱わない。約99％は社内の操作通過に関する報告で、安全性の保証ではない。実用性・再現性は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Google DeepMind公式記事 https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/ 。関連白書 https://deepmind.google/documents/63/SecurityOversightAgent.pdf 。

## 変更履歴

- 2026-12-23: 初回登録
