---
name: "Spark-TTS"
genre: "tts-audio"
url: "https://github.com/SparkAudio/Spark-TTS"
repo: "SparkAudio/Spark-TTS"
license: "Apache-2.0"
stars: 10969
language: "Python"
created: "2025-02-25"
updated: "2025-04-09"
forks: 1149
open_issues: 202
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 7196
archived: false
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135543159413178590"]
fetched_at: "2026-12-23T11:52:01.016422+00:00"
---

# Spark-TTS

## 出来ること

- 参照音声を使ったゼロショット音声クローン、声の高さや話速などを指定した音声生成を提供する。READMEでは言語間の音声クローンとコードスイッチングにも対応すると説明している。

## 目的・背景

- Qwen2.5を基盤とするTTS。作者によれば、LLMが予測したコードから音声を直接再構成し、追加の生成モデルを不要にする設計。

## 依存関係

- PyTorch 2.5以上、Python 3.12以上。Conda環境とrequirements.txtを使用する。モデルはSparkAudio/Spark-TTS-0.5Bを別途取得する。

## 実行条件

- READMEの導入手順はLinux向け。WindowsはREADMEから案内される別のIssueを参照。推論例ではdevice 0を指定する。TritonとTensorRT-LLMによる配信例もある。

対応言語: 音声合成は中国語と英語。作者は言語間の音声クローンにも言及。（出典: https://github.com/SparkAudio/Spark-TTS）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linuxでリポジトリを取得し、CondaでPython 3.12環境を作成してrequirements.txtをインストールする。Hugging Faceからモデルをpretrained_models/Spark-TTS-0.5Bへ取得する。exampleディレクトリでbash infer.shを実行するか、READMEのcli.inference例に合成文、参照音声とその書き起こし、モデルディレクトリ、保存先を指定する。

## 変更履歴

- 2026-12-23: 初回登録
