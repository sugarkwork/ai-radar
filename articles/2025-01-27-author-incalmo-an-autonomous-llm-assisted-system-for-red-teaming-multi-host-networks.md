---
name: "Incalmo: An Autonomous LLM-assisted System for Red Teaming Multi-Host Networks"
genre: "article"
url: "https://arxiv.org/abs/2501.16466"
published: "2025-01-27"
flags: ["unverified"]
risk_notes: "unverified：記載の性能・時間・費用は論文著者によるMHBench上の報告で、独立した再現確認ではない。評価はエミュレートされた40環境（各22〜50ホスト）に関するもので、実ネットワークや実運用での有効性を示すものではない。投稿文の「Haiku 3.5でも完全な攻撃チェーンを実行」「MITRE ATT&CK技術一致度92%以上」「AnthropicのGTG-1002帰属は根拠がない／偽旗」といった主張は、この論文ページで確認した要旨からは裏付けられない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2130624769850744923"]
fetched_at: "2026-12-28T13:44:36.932044+00:00"
---

# Incalmo: An Autonomous LLM-assisted System for Red Teaming Multi-Host Networks

## テーマ

- LLM支援による複数ホストのレッドチーム演習を扱う研究論文。Incalmoは、LLMが高レベルの宣言的タスクを計画し、ドメイン固有のタスクエージェントが実行する構成で、補助サービスがコンテキストと取得済み資産を管理する。

## 著者の主張

- 著者らは、22〜50ホストのエミュレート環境40件からなるMHBenchで、Incalmoが37件、比較対象のLLM支援システムが3件で重要資産を取得したと報告。成功した攻撃は12〜54分、LLM利用料は15米ドル未満だったと要旨に記載している。これらは著者らの評価結果である。

## 裏取り・注意点

- arXivの論文ページで確認できた範囲では、投稿にあるHaiku 3.5の完全な攻撃チェーン実行、MITRE ATT&CK一致度92%以上、AnthropicのGTG-1002帰属に関する断定は確認できない。論文の評価はエミュレート環境についての著者報告であり、独立実測や実ネットワークでの有効性確認を意味しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料：arXiv論文ページ（要旨、著者、投稿日、改訂日） https://arxiv.org/abs/2501.16466

## 変更履歴

- 2026-12-28: 初回登録
