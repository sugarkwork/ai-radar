---
name: "HarnessTax: How Much Does the Harness Matter for Coding Agents?"
genre: "article"
url: "https://arxiv.org/html/2612.05657"
published: "2026-12-03"
flags: ["unverified"]
risk_notes: "unverified。論文記載の実験を独立に再現・検証しておらず、実用上の再現性も未確認。著者らはSWE-bench LiteとTB2を各30タスク抽出、TB4をCPUタスク各1回実行と記載し、成功率差の検出力にも限界があるとしている。結果は論文記載のモデル、ハーネス、設定、タスク、価格表に依存する。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/OLDPANN/status/2135775210980987186"]
fetched_at: "2026-12-24T02:47:10.788893+00:00"
---

# HarnessTax: How Much Does the Harness Matter for Coding Agents?

## テーマ

- コーディングエージェントのモデルを固定して実行環境（harness）を変えたとき、タスク成功率と費用がどう変化するかを比較した研究論文。Claude Code、Codex CLI、Piを中心に、SWE-bench Lite、Terminal-Bench 2.0／4.0、Terminal-Bench Science 0.1で評価し、サブエージェント、ツール構成、ツール出力処理、コンテキスト圧縮などの要素も調べている。

## 著者の主張

- 著者らは、同一モデルではハーネス変更による成功率の差が小さい場合でも費用差が大きくなり得ると報告する。論文の例では、SWE-bench LiteでGPT-5.6 Lunaを使ったClaude Codeの費用はPiの5.1倍で、成功率差は+2.2ポイント。Piは4ツール構成で4ベンチマークすべての費用・成功率のパレート前線上にあったと述べる。また、Codexのサブエージェント有効化はTB2で費用を3倍にした一方、成功率を統計的に有意には改善しなかったと報告する。これらは論文著者による実験結果の報告であり、独立実測ではない。

## 裏取り・注意点

- 論文の手順は、各モデルを同じタスク上で各ハーネスに実行し、ベンチマーク公式検証器で成功を判定、記録されたトークンを単一の公式価格表で費用換算するもの。SWE-bench LiteとTB2は各30タスクを抽出してタスクごとに3回、TB4は全63 CPUタスクを1回、TB-Scienceは全70タスクを6モデルで1回実行したと記載されている。著者らは、失敗の有意差が検出されないことは同等性の証明ではなく、少数タスクでは10ポイントの成功率差を検出する力が限られると説明している。論文の数値・結論は著者の報告として掲載し、他のモデル、バージョン、設定やタスクへ一般化できるとは断定しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Melissa Z. Panほか, “HarnessTax: How Much Does the Harness Matter for Coding Agents?”, arXiv:2612.05657v1。論文本文に研究設計、比較条件、分析方法、結果および限界が記載されている。

## 変更履歴

- 2026-12-24: 初回登録
