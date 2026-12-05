---
name: "MaAI-Synth"
genre: "tts-audio"
url: "https://github.com/MaAI-Kyoto/MaAI-Synth"
repo: "MaAI-Kyoto/MaAI-Synth"
license: "unknown"
stars: 19
language: "Python"
created: "2026-11-22"
updated: "2026-11-23"
forks: 1
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 141207
archived: false
flags: ["unverified"]
risk_notes: "README記載の必要GPU容量は既定構成を前提とする。日本語を含む対応言語の範囲は、提示されたREADME部分では確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/inokoj/status/2124652450707849686"]
fetched_at: "2026-11-24T02:36:19.585606+00:00"
---

# MaAI-Synth

> 出典の確認日時: 2026-11-24 02:36 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- LLMで二者の会話シナリオと台本を作成し、発話ごとに音声合成した後、MaAIで発話開始時刻や相づちを配置して、話者別チャンネルのステレオ音声と時間情報付き書き起こしを生成する。READMEは、生成物を全二重音声対話モデルの学習データに直接利用できると説明している。

## 目的・背景

- 台詞を順番に読み上げる形式ではなく、発話の間、短い重なり、相づちを含む自然な会話音声を合成することを目的としている。READMEには、既定モデルを使って生成した10,000対話の分析として、話者交替時の間隔中央値0.21秒、重なり12.8%と記載されている。これは作者による生成結果の報告であり、独立した実測ではない。

## 依存関係

- README記載の既定構成では、LLMにGemma 4 31B（vLLM）、音声合成にIrodori-TTS-v4.1-Small-Yomi、発話タイミングと相づち配置にMaAIを使う。依存パッケージはStage 1–2用のrequirements.txt、TTS用のrequirements-tts.txt、およびMaAIのセットアップスクリプトで導入する。

## 実行条件

- Linux、Python 3.10以降が必要。既定LLMに48 GBのNVIDIA GPU、TTSサーバーに約8 GB、Stage 3に数GBのGPUメモリが必要とREADMEに記載されている。Stage 1–2はLLMサーバーと通信するため、クライアント側GPUは不要。TTSサーバー用の別環境はPython 3.12とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、仮想環境を作成してrequirements-tts.txtを導入する（PyTorchはCUDAに合うビルドを先に導入）。scripts/setup_maai.shでMaAIをセットアップし、LLMとIrodori-TTSの各サーバーを起動する。続いて `python pipeline/main.py --config configs/ft_v1.yaml --target 2` と `python pipeline/generate_tts.py --config configs/ft_v1.yaml --retime-refine --gpu 0` を実行する。

## 変更履歴

- 2026-12-05: 初回登録
