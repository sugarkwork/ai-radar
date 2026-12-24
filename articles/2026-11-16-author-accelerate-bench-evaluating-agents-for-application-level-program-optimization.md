---
name: "Accelerate Bench: Evaluating Agents for Application-Level Program Optimization"
genre: "article"
url: "https://arxiv.org/abs/2611.20882"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "論文の評価値は各エージェント・タスクにつき単一実行の結果であり、著者らの報告として扱う。性能値は利用者環境で独立再測定していない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123038516955451790"]
fetched_at: "2026-12-24T04:44:30.414461+00:00"
---

# Accelerate Bench: Evaluating Agents for Application-Level Program Optimization

## テーマ

- Accelerate Benchは、科学計算アプリケーションを対象に、コーディングエージェントが出力の正しさを保ちながら実行を高速化できるか評価するベンチマーク。論文要旨によると、32件のCPU最適化タスクがあり、各タスクは動作するプログラム、ワークロード、正しさの要件、計測境界、許可される編集範囲を定める。

## 著者の主張

- 著者らはベンチマークv1.1で、モデルとハーネスを組み合わせた16件を評価し、Score@1が25.5〜67.4%だったと報告する。上位2件は32タスク中22件以上で2倍以上の高速化を達成し、残る14件は8〜17件だった。制御再実行では、同一ソースコードでもビルド・実行設定により基準比0.29〜2.12倍となり、あるコード変更の効果が別設定との組み合わせで約1.01倍または6.4倍になったと報告している。

## 裏取り・注意点

- 論文の手順から得られる実務上の要点は、代表的な入力と維持すべき出力条件を定め、計測する区間を固定し、ビルド・実行設定を結果と一緒に記録すること。公開テストによる反復と、別の検証器による最終的な正しさ・時間の確認を区別する。ランキングは各エージェント・タスクにつき1回の実行に基づくため、小さな差はその条件付きの結果として読む。ここに記した性能値は本環境で独立再測定していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・要旨（arXiv）: https://arxiv.org/abs/2611.20882
著者の公式リポジトリREADME: https://github.com/AdAstraAbyssoque/accelerate-bench
配布アーカイブREADME: https://huggingface.co/datasets/AdAstraAbyssoque/accelerate-bench

## 変更履歴

- 2026-12-24: 初回登録
