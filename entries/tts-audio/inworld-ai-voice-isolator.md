---
name: "Voice Isolator"
genre: "tts-audio"
url: "https://github.com/inworld-ai/voice-isolator"
repo: "inworld-ai/voice-isolator"
stars: 737
forks: 64
open_issues: 3
size_kb: 32070
language: "Python"
created: "2026-11-16"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 5
commits_90d: 7
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/Machinedelusion/status/2123621604852670743"]
fetched_at: "2026-12-25T08:54:43.034616+00:00"
---

# Voice Isolator

## 出来ること

- READMEによると、録音やライブ音声から背景ノイズ・音楽を分離できる。オフラインでは主話者、全話者、ステレオの歌声を選択できる。ストリーミングでは主話者を抽出し、先読みを0・20・40 msから選べる。20 ms先読みの例ではアルゴリズム遅延は63 ms。作者は、大きなドラム音の下で歌声の明瞭さが低下したり、持続音や加工された音で歌声が途切れたりする場合があると説明している。失われた高域は復元しない。

## 目的・背景

- 通話・配信の音声や録音素材から声を取り出すためのツール。READMEでは、オフライン処理は音声の自然な残響を保持し、ストリーミング処理は先読みを制限した構成と説明している。音声ネットワークはSTFT、帯域分割、7つの二経路ブロック、帯域別ヘッド、iSTFTで構成され、歌声用ポリシーはステレオ分岐を追加する。作者のVIBE評価用データは非配布。

## 依存関係

- Python 3.10以上、PyTorch 2.1以上が必要。初回使用時に既定の重みをダウンロードして検証する。高速化用のCUDA Mambaカーネルは `pip install "inworld-voice-isolation[fast]"` で追加できる。

## 実行条件

- CUDA、Apple siliconのMPS、CPUの順で自動選択する。MPSにはPyTorch 2.6以上が必要。`--device` で明示指定できる。READMEではv1.5をNVIDIA A100とCPUで試験したと報告している。長い録音では入力と出力をメモリに保持するためRAMが必要。float16ではNaNが発生し得るため、作者は使用を避けるよう案内している。コードと重みはREADME上Apache-2.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install inworld-voice-isolation` で導入し、`voice-isolate input.wav clean.wav` を実行する。全話者を残す場合は `--policy both`、ステレオの歌声と伴奏を分ける場合は `--policy vocals` を指定する。既定では背景音も別WAVに保存する。ストリーミングのファイル処理は `voice-isolate input.wav streamed.wav --mode streaming --lookahead 2`。デバイス確認には `voice-isolate-doctor` を使用する。

## 変更履歴

- 2026-12-25: 初回登録
