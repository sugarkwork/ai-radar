---
name: "Mobile AI Factory: Building Specialized Language Models for Your Mobile Device"
genre: "article"
url: "https://arxiv.org/abs/2611.13509"
published: "2026-11-10"
flags: ["unverified"]
risk_notes: "論文の評価結果は著者らの報告であり、独立した再現確認ではない。公式READMEによると学習と量子化評価にはCUDA GPUが必要で、実行環境はSlurmクラスタを想定している。また、READMEは論文コードの一部を収録したものとしているため、論文の全実験を同じ条件で再現できるかは未確認。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2122798195780571559"]
fetched_at: "2026-12-23T06:26:35.442733+00:00"
---

# Mobile AI Factory: Building Specialized Language Models for Your Mobile Device

## テーマ

- 対象タスクとスマートフォンに合わせて、小型言語モデルを微調整・量子化する「Mobile AI Factory」の設計と評価を扱う論文。

## 著者の主張

- 著者らの設計では、まず対象端末のモデル・量子化・ランタイム・バックエンドを実測して適合する候補を絞り、タスクの評価セットと目標を設定する。小さいモデル群から探索し、各反復で学習率などのハイパーパラメータ調整、実データの追加、失敗カテゴリを狙った合成データの追加のいずれかを試す。LoRAで微調整した候補を評価し、精度が下がれば以前の最良候補へ戻す。目標に届かなければ次のモデル規模へ進む。論文は10タスク・4台のAndroid端末で評価したと報告している。性能比較や改善幅は著者らの実験報告として扱う。

## 裏取り・注意点

- arXiv本文に設計、評価手順、実験条件と著者らの結果が記載されている。論文が示す手順の出典は論文そのもの。公式GitHub READMEでも、タスク・端末に応じてモデル規模、量子化、学習データ、ハイパーパラメータを探索し、量子化済みモデルを評価するパイプラインとして説明されている。READMEの実行案内はPython 3.11以上、CUDA GPU、Slurmクラスタを前提とし、学習用環境のセットアップやSlurmランチャーの実行例を示す。READMEはリポジトリが論文コードの一部を含むと記載している。実機での動作や論文結果の独立再現は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文: https://arxiv.org/abs/2611.13509
論文本文: https://arxiv.org/html/2611.13509
著者らの公式リポジトリREADME: https://github.com/evanly-gh/SLM_Factory

## 変更履歴

- 2026-12-23: 初回登録
