---
name: "ATLAS: Agentic ASR Tuning for Research Labor Scaling"
genre: "article"
url: "https://arxiv.org/abs/2612.17287"
published: "2026-12-10"
flags: []
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/LenardReads/status/2132364967420834146"]
fetched_at: "2026-12-26T18:45:41.803383+00:00"
---

# ATLAS: Agentic ASR Tuning for Research Labor Scaling

## テーマ

- ESPnet3上で低リソース言語のASRレシピを反復調整するエージェントワークフローATLASの設計と評価を扱う論文。

## 著者の主張

- 著者らは、自然言語の研究目標と初期レシピを与えると、ATLASが実験の提案・実装・実行・デバッグ・結果の解釈を反復し、後続実験に使う知識を蓄積すると説明している。論文では7言語の低リソースASRとLibriSpeech 100時間サブセットを評価し、多くの言語で非エージェント方式に近い性能を得ながら人手の試行錯誤を減らしたと報告している。これらは論文著者による説明と実験報告。

## 裏取り・注意点

- 論文本文には、実験状態を過去の証拠・蓄積知識・ESPnet3環境・人が記述した目標として扱い、結果を次の試行へ反映する流れが記載されている。低リソース評価では各言語40 GPU時間の予算を設定し、Optuna、ゼロショット認識、専門家による調整などと比較したと報告。研究者自身のデータ・言語での実用性や再現性は、この論文の記述だけから独立には確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページと論文PDF。

## 変更履歴

- 2026-12-26: 初回登録
