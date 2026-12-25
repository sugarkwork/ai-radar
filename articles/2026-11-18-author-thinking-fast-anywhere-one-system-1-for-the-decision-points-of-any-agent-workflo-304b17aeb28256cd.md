---
name: "Thinking Fast, Anywhere: One System-1 for the Decision Points of Any Agent Workflow"
genre: "article"
url: "https://arxiv.org/html/2611.23751v1"
published: "2026-11-18"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/itarutomy/status/2123755742104596895"]
fetched_at: "2026-12-25T21:49:09.867872+00:00"
---

# Thinking Fast, Anywhere: One System-1 for the Decision Points of Any Agent Workflow

## テーマ

- 手順書（SKILL.md）から有限の選択肢を選ぶ判断箇所を抽出し、軽量なSystem-1モデルに任せるエージェント枠組みAnyS1の研究論文。

## 著者の主張

- 論文では、手順を決定的処理D、選択式判断E、自由生成Gに分け、Dはコード、GはSystem-2、EはSystem-1で処理する構成を提案。System-1の確信度が閾値に届かない判断はSystem-2へ戻す。1,072件の公開スキルから判断点を抽出し、コンテナ内で実行したタスクの状態を使って4Bのポインタモデルを学習したと報告している。3つのベンチマーク評価では、DeepSeek-V4.1-FlashをSystem-2に用いたwarm設定で平均89%のエピソード費用削減、GPT-6 Solでは平均82%を報告。これらは論文内の実験結果であり、一般のワークフローで同じ効果が得られることを示すものではない。

## 裏取り・注意点

- 論文本文で確認できる評価では、費用削減の大部分はスキルを明示的なD/E/Gワークフローにコンパイルした効果で、AnyS1による追加削減は限定的。warm設定は対象ワークフローごとに約50件のSystem-2実行を要する。著者らは、評価対象のスキルコンパイルがベンチマークごとにルールベースまたは既存スキル集の変換であり、任意のリポジトリ内スキルを自動コンパイルすることは今後の課題と記載。ゲートを外した評価ではALFWorldの成功率が96.3%から40.3%に低下した。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文HTML版（arXiv v1）。著者・公開日、手法、評価値、制約はいずれも論文本文に記載された内容。

## 変更履歴

- 2026-12-25: 初回登録
