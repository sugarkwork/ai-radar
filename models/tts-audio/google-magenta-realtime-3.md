---
name: "Magenta RealTime 3"
genre: "tts-audio"
url: "https://huggingface.co/google/magenta-realtime-3"
model: "google/magenta-realtime-3"
license: "cc-by-4.0"
flags: ["unverified"]
risk_notes: "公式モデルカードには学習・推論時のハードウェア要件や推論時の具体的な実行環境が記載されていないため、利用環境への適合性は不明。"
downloads: 73139
likes: 731
created: "2026-12-07"
updated: "2026-12-07"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/toyxyz3/status/2130756048231522383"]
fetched_at: "2026-12-28T08:09:36Z"
---

# Magenta RealTime 3

## 出来ること

- ライブ音声入力に応じて、同期した音楽伴奏をリアルタイムに生成する音楽モデル。入力音声、テキストまたは音声のスタイル指定、伴奏パート指定を条件にする。出力はステレオ48 kHz音声として復号される音声フレーム。これらはGoogle DeepMindのモデルカードに記載された機能で、独立した動作検証結果ではない。

## 目的・背景

- Google DeepMindは、ライブ演奏や即興などのリアルタイムな人間とAIの共同制作を想定用途として挙げている。モデルカードによれば、Magenta RealTime 3はSpectroStream、MusicCoCa、2.3Bパラメータのストリーミングencoder-decoderモデルで構成される。評価指標と結果は今後の技術報告で共有予定とされている。

## 収録ファイル

- Hugging Faceの配布ページにはモデルチェックポイントなどが掲載されている。ページ上のモデルサイズ表示は13.7 GB。

## 実行条件

- モデルカードは、入力音声トークン、スタイル指定、伴奏パート指定と各種guidance値を説明している。推論に必要な具体的なOS、ハードウェア、メモリ量、依存関係はモデルカードに明記されていない。コードはApache 2.0、重みはCC BY 4.0と記載され、別途利用条件も示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードは利用例について公式Get StartedページとGitHubリポジトリを案内している。モデルカード記載の推奨開始値はtemperature 1.0、top-k 30、style guidance 1.4、input-audio guidance 0.6、role guidance 3.6。実際の導入・実行手順や出力品質はここでは独立検証していない。

## 変更履歴

- 2026-12-28: 初回登録
