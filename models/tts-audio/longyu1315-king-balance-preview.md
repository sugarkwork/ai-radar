---
name: "King Balance Preview"
genre: "tts-audio"
url: "https://huggingface.co/longyu1315/king-balance-preview"
model: "longyu1315/king-balance-preview"
license: "other"
flags: ["unverified"]
risk_notes: "投稿の「Suno v6.1の2倍」は、作者が単一プロンプトで各5生成を比較したMuQ埋め込みの平均コサイン距離の比（King Balance 0.1867、Suno 0.0921、2.03倍）に対応する。編曲の多様性全般が2倍とする証拠は確認できない。音質改善は作者の報告であり、WildSongBenchの各指標はベースと近い値。ライセンスは独自条件のため利用前にLICENSEを確認。"
downloads: 202
likes: 16
created: "2026-12-16"
updated: "2026-12-17"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/SlipperyGem/status/2133620038104195561"]
fetched_at: "2026-12-25T01:56:00Z"
---

# King Balance Preview

## 出来ること

- 音楽の説明文と歌詞を入力し、ボーカルを含む楽曲を生成するモデル。作者は空間的な音場、声の質感、楽器の忠実度を重視した追加学習と説明している。

## 目的・背景

- 作者は、聴取者の好みを単一の平均にまとめず、多様な好みの分布を扱うことを目標としている。King Balanceは10k規模の学習版。単一プロンプト比較の距離指標は作者の測定であり、独立した品質評価は未確認。

## 収録ファイル

- モデルカードによると、追加学習済みBF16言語モデル（lm/、lm/loop/）、DiT、decoder、drafter、推論スクリプト、評価用プロンプトを収録。配布モデルの重みは自己完結型。

## 実行条件

- 作者の手順はPython、acemusicのPyTorch実行環境、CUDAデバイスを使用。推奨設定はBF16、loop_depth=2、use_plan=True、use_abc=False、15ステップのab3 Whole-Song DiT。必要VRAMの下限はモデルカードで確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- acemusic[pytorch]をACE-Music-V1-FlashのGitHubから導入し、Hugging Face CLIで対象リポジトリを取得する。付属のinference/fast_generate.pyに--model-dir、--caption、--lyrics、--output-dir、--devices cuda:0を渡す。代替としてpython -m acemusic.generateを--bits 16 --whole-song --staged --draft-text 0 --draft-music 0で使う手順も掲載されている。

## 変更履歴

- 2026-12-25: 初回登録
