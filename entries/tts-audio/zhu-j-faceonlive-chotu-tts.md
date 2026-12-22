---
name: "Chotu-TTS"
genre: "tts-audio"
url: "https://github.com/zhu-j-faceonlive/Chotu-TTS"
flags: ["unverified"]
risk_notes: "unverified。速度・初回音声遅延は作者の報告値。実用性と再現性は未確認。日本語対応は添付READMEから確認できない。"
repo: "zhu-j-faceonlive/Chotu-TTS"
stars: 116
forks: 3
open_issues: 0
size_kb: 12123
language: "JavaScript"
created: "2026-12-20"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134802411961397352"]
fetched_at: "2026-12-21T07:32:14.962181+00:00"
---

# Chotu-TTS

## 出来ること

- 英語のストリーミング音声合成、WAV保存、音声チャンク出力、8種類の音声の混合。READMEにはLLM応答の読み上げ、OpenAI互換サーバー、ブラウザーでの利用例がある。

## 目的・背景

- 音響モデルとボコーダーを単一のONNXファイルにまとめ、CPU上でテキスト到着中に音声生成を開始する設計。作者は既定の0.99 MBモデルで約98倍の実時間速度を報告している。

## 依存関係

- Python利用ではrequirements.txtのインストールが必要。初回に13 MBの英語発音モデルを取得する。READMEによればPyTorch、GPU、APIキーは不要。

## 実行条件

- Python 3.10以上。ブラウザー向けにはWebAssemblyとJavaScriptのWorkerを使用する。OpenAI互換サーバーの例ではFastAPIとUvicornを追加する。

対応言語: 音声合成は英語。内蔵音声には米国英語と英国英語がある。（出典: https://github.com/zhu-j-faceonlive/Chotu-TTS）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- git clone https://github.com/zhu-j-faceonlive/Chotu-TTS.git
cd Chotu-TTS
pip install -r requirements.txt
python chotu_tts.py "The voice you are hearing right now fits inside one megabyte." -o hello.wav

## 変更履歴

- 2026-12-22: 初回登録
