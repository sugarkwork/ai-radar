---
name: "ProtoGuard: Safe and Token-Efficient LLM Agent Interaction Through Formal Protocols"
genre: "article"
url: "https://arxiv.org/abs/2612.48936"
published: "2026-12-30"
flags: ["unverified"]
risk_notes: "GCRなどの数値は著者によるベンチマーク報告です。独立再現や実運用での効果は未確認で、論文もタスク固有のエージェント出力の意味的正しさを保証するものではありません。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/twryunosuke/status/2138783276601094191"]
fetched_at: "2027-01-01T12:25:56.928136+00:00"
---

# ProtoGuard: Safe and Token-Efficient LLM Agent Interaction Through Formal Protocols

## テーマ

- MPST（マルチパーティセッション型）を基に、LLMエージェント間のやり取りを形式プロトコルとして検証し、実行時にも適合性を監視する ProtoGuard の研究。

## 著者の主張

- 論文の概要によると、ProtoGuardはLLMで全体プロトコルを下書きし、形式的妥当性を検査・修正したうえで役割ごとの契約を導出する。契約はエージェントへの指示、決定的モニタリング、配信前ゲート、プロトコルを考慮したスケジューリングを通じて実行を統制する。著者の評価では、skills-only構成のマクロ平均GCR 4.1%に対し、完全構成では98.9%となり、実行時統制により配信されたプロトコル違反がなくなったと報告している。

## 裏取り・注意点

- arXivの論文ページでタイトル、要旨、投稿日を確認。掲載された性能値は著者のベンチマーク評価であり、独立再現や実運用での効果は未確認。プロトコル適合の保証は、エージェントが生成するタスク内容そのものの意味的正しさを保証するものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- ProtoGuard論文（arXiv:2612.48936v1）。arXiv掲載日は2026-12-30。

## 変更履歴

- 2027-01-01: 初回登録
