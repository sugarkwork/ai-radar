---
name: "Granary-v2: Scalable Multilingual Speech Data Curation for Predictable and Controllable Model Outputs"
genre: "article"
url: "https://arxiv.org/abs/2611.28248"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "本文に記載された処理性能や下流モデルの評価値は著者らの報告であり、独立に再測定した結果ではない。公開データは処理済みコレクション全体の一部と記載されている。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ArxivSound/status/2125226663701274649"]
fetched_at: "2026-12-28T03:08:39.285415+00:00"
---

# Granary-v2: Scalable Multilingual Speech Data Curation for Predictable and Controllable Model Outputs

## テーマ

- 多言語音声データから、音声に忠実な文字起こし、表記を整えた文字起こし、フィラー等を除いた形式、コードスイッチ表記、字幕・質問応答・翻訳などの学習ターゲットを作るGranary-v2のキュレーションシステムを説明する技術報告。

## 著者の主張

- 著者らは、Granary-v2が48言語を対象とし、メタデータ抽出・ASRラベル付け・テキストラベル生成の3工程を備えると報告している。品質フィルタ適用時の英語9ベンチマーク平均WERは4.91%から4.67%に低下したとしている。これらは論文中の著者報告値。

## 裏取り・注意点

- 論文本文と付録には、言語別ASRモデルの振り分け、音声区間化、テキスト変換、構造・一致度による品質判定、失敗時の再開用記録などの説明がある。処理設定やラベル生成プロンプトも付録に掲載されている。公開サブセットは全処理データの一部で、論文は特定コーパス由来のラベル等が公開対象外と説明する。実装・性能値は論文の記述に基づき、ここでは独立実測していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文（要旨・本文・付録）: https://arxiv.org/abs/2611.28248 ; https://arxiv.org/html/2611.28248v1

## 変更履歴

- 2026-12-28: 初回登録
