---
name: "CROWS: A Multilingual Speech Corpus and a Curation Framework for Adversarially Incentivized Crowdsourcing"
genre: "article"
url: "https://arxiv.org/abs/2612.36307"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "データ規模や実験結果、フィルタリング手法の有効性は論文著者の報告であり、独立した再現・検証は確認していない。自動判定は論文中でも代理指標として扱われ、誤判定や言語ごとのばらつきがあると説明されている。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AudioAndSpeech/status/2135673172758315202"]
fetched_at: "2026-12-23T18:44:01.306176+00:00"
---

# CROWS: A Multilingual Speech Corpus and a Curation Framework for Adversarially Incentivized Crowdsourcing

## テーマ

- 報酬付きの多言語音声クラウドソーシングで生じる、対象言語外の発話、読み上げ内容の不一致、合成音声などの問題を扱う研究論文。著者はCROWSデータセットと、投稿単位および投稿者プロフィール単位の証拠を組み合わせるキュレーション枠組みを報告している。

## 著者の主張

- 論文によると、収集データは16言語を対象とし、約546万件の投稿から約82.1万発話を選別した。手順は、投稿者の基準音声との照合、発話長の確認、言語識別、合成音声リスク判定、プロンプトとの内容一致判定、投稿者プロフィール単位の除外を段階的に適用するもの。内容一致では（WER ≤ 0.3 または CER ≤ 0.2）かつ SS ≥ 0.9 の条件を記載している。これらの規模、閾値、結果は著者による報告。

## 裏取り・注意点

- arXivの論文ページとPDFでタイトル、著者、公開日、手法の記述を確認。論文は言語識別や合成音声判定などを代理指標として説明し、誤判定の可能性や言語別の差も記載している。データセットの独立検証や手法の再現性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文ページ: https://arxiv.org/abs/2612.36307
論文PDF: https://arxiv.org/pdf/2612.36307

## 変更履歴

- 2026-12-23: 初回登録
