---
name: "Thinking Less, Answering Faster: RL Fine-Tuning Gemma 4 for BigQuery Conversational Analytics with Tunix on TPUs"
genre: "article"
url: "https://developers.googleblog.com/thinking-less-answering-faster-rl-fine-tuning-gemma-4-for-bigquery-conversational-analytics-with-tunix-on-tpus/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "記事の手法と効果は著者報告。unverified。実用・再現性は独立に未確認。学習コードは公開予定と記載されている。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/OLDPANN/status/2134949792241369425"]
fetched_at: "2026-12-21T14:01:15.790366+00:00"
---

# Thinking Less, Answering Faster: RL Fine-Tuning Gemma 4 for BigQuery Conversational Analytics with Tunix on TPUs

## テーマ

- TunixとTPU v6eを用い、Gemma 4 31Bの複数ターンSQLエージェントをGRPOで調整する報酬設計。正答を維持しながら思考トークンと不要なツール呼び出しを減らす手法を解説する。

## 著者の主張

- 各プロンプトから8試行を生成し、正しいSQLと最終回答の条件を満たす群と、それ以外に分ける。正答群の最低報酬が不正答群の最高報酬を上回るよう重みを設定する。正答群では思考・ツール呼び出し等のコストを比較し、不正答群では形式、SQL実行、類似度に部分点を与える。思考が15トークン未満のSQLターンにも罰則を設ける。著者はBIRD-devとBigQuery評価で思考トークンが平均44.4%減少したと報告する。

## 裏取り・注意点

- 公式記事で報酬関数の疑似コードとGRPO設定を確認。学習には408タスク、135の読み取り専用SQLite DBを使用。実行精度の改善はBIRD-devでは統計的に有意とされていない。26.4%の時間短縮は同一GPU上のローカルSQLite評価で、実運用BigQueryの時間は負荷変動のため未掲載。元投稿の精度改善は2.48ポイントのマクロ平均として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Google Developers Blog、Sravan Bodapatiほか、2026-12-18。記事のReward shaping for GRPO in RL、Results、A note on latencyを参照。

## 変更履歴

- 2026-12-22: 初回登録
