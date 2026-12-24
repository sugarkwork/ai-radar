---
name: "VAE Rhythm: Temporal Decoding Traces for AI-Generated Video Detection"
genre: "article"
url: "https://showlab.github.io/vae-rhythm/"
published: "2026-11-16"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2123325404932985175"]
fetched_at: "2026-12-24T23:14:32.246403+00:00"
---

# VAE Rhythm: Temporal Decoding Traces for AI-Generated Video Detection

## テーマ

- 動画生成パイプラインの時間方向の痕跡「VAE Rhythm」を、生成動画検出の手がかりとして利用する研究。

## 著者の主張

- 著者らは、動画VAEのフレーム群の位置に応じて再構成誤差が周期的に変化する現象を利用し、位相スキャンによる学習不要のスコア、既存検出器への追加、CaDet用の学習データ生成を提案している。論文ページでは、39 variants・31 generatorsで痕跡を調べ、DF26で学習不要スコアが再学習した15ベースラインを上回り、19検出器への追加でAUROCが6.7〜23.7%向上したと報告している。これらは著者らの評価結果であり、独立検証ではない。

## 裏取り・注意点

- ページ記載の手順は、凍結した動画VAEで連続する開始オフセットからクリップを再構成し、誤差の周期性を測るもの。検出の手がかりであり、単独で出自を確定する根拠とは限らない。論文ページはプレプリントとして掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Show Labの論文ページおよびarXiv掲載情報を参照。

## 変更履歴

- 2026-12-24: 初回登録
