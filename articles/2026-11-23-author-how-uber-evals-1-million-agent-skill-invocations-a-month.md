---
name: "How Uber Evals 1 Million Agent Skill Invocations a Month"
genre: "article"
url: "https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/"
published: "2026-11-23"
flags: ["unverified"]
risk_notes: "利用回数やコスト削減率などの数値はUberによる社内計測の報告。記事には独立検証の詳細や各比較の全条件が示されていない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/shubh6200/status/2126163007969579361"]
fetched_at: "2026-12-04T11:38:22.615418+00:00"
---

# How Uber Evals 1 Million Agent Skill Invocations a Month

## テーマ

- Uberが社内で多数のエージェント用スキルを配布・運用するための仕組みと、評価・改善の方法を解説する記事。スキルをMarkdownの指示、スクリプト、参照資料で構成し、共有リポジトリ、段階別のマーケットプレイス、CLIで複数エージェントへ配布する設計を紹介している。

## 著者の主張

- 著者らは、利用状況の計測、評価用プロンプトによる比較、利用者からのフィードバックを組み合わせてスキルの品質を改善すると述べる。決定的な作業をスクリプトに移すCode Modeや、処理を安価なモデルのworkerへ委譲する方法などを挙げ、社内計測で一部スキルのコスト低下を報告している。これらの数値は記事中のUberによる報告である。

## 裏取り・注意点

- 記事本文で確認できた手法として、スキルを段階別に管理すること、利用時のイベントから利用状況を集計すること、固定ケース・実際のプロンプト・作者評価を含む評価セットを用いることが説明されている。著者らは、イベントにプロンプト本文やファイル内容を含めないと記載している。利用回数や改善率はUberの社内環境に関する報告で、記事だけから独立に再現・検証できる測定条件は限定的。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Uber Engineeringの記事。公開日: 2026-11-23。
https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/

## 変更履歴

- 2026-12-04: 初回登録
