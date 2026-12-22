---
name: "AudioLDM 2: Learning Holistic Audio Generation with Self-supervised Pretraining"
genre: "article"
url: "https://audioldm.github.io/audioldm2/"
published: "2023-08-10"
flags: ["unverified"]
risk_notes: "投稿はcvsspの重みのライセンスをCC BY-NC-ND 4.0と述べているが、確認したHugging Faceのcvssp/audioldm2モデルカードはCC BY-NC-SA 4.0と表示。投稿記載のライセンスと不一致のため、利用前に対象checkpointの現行条件を確認すること。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2135246458026684428"]
fetched_at: "2026-12-22T17:13:39.690069+00:00"
---

# AudioLDM 2: Learning Holistic Audio Generation with Self-supervised Pretraining

## テーマ

- AudioMAE由来のLanguage of Audio（LOA）表現を介して、音声・音楽・音声合成を共通の生成枠組みで扱うAudioLDM 2の研究紹介。

## 著者の主張

- 著者らの説明では、AudioMAEによる音声表現をGPT-2で予測し、そのLOAを条件にしたlatent diffusion modelで音声を生成する。公式記事はテキストからの音声・音楽生成例、LJSpeechとGigaSpeechの音声合成例、画像からの音声生成例を掲載している。これらは著者らによる説明・デモであり、独立した実測評価とは区別する。

## 裏取り・注意点

- 公式GitHub READMEには、CLIで単一またはリスト形式のプロンプトを指定する例、seedやcheckpointの選択肢が記載されている。ただしこれは指定記事とは別の資料なので、記事掲載手順の根拠にはしない。投稿の木製カート例と候補を聴いて選ぶ基準は確認した公式記事には見当たらない。Hugging Faceのcvssp/audioldm2モデルカードではライセンスがCC BY-NC-SA 4.0と表示され、投稿のCC BY-NC-ND 4.0という記載と食い違う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式研究記事: https://audioldm.github.io/audioldm2/
公式リポジトリREADME（CLI記述の照合用）: https://github.com/haoheliu/AudioLDM2/blob/main/README.md
cvssp/audioldm2モデルカード（ライセンス表示）: https://huggingface.co/cvssp/audioldm2

## 変更履歴

- 2026-12-22: 初回登録
