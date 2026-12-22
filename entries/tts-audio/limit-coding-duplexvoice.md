---
name: "小澜 · DuplexVoice"
genre: "tts-audio"
url: "https://github.com/limit-coding/DuplexVoice"
repo: "limit-coding/DuplexVoice"
license: "MIT"
stars: 53
language: "Python"
created: "2026-12-20"
updated: "2026-12-20"
forks: 3
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 39
archived: false
flags: ["unverified"]
risk_notes: "作者は Apple M2・16 GB・macOS 26.6.2 でテストしたと記載。より古いmacOSでの互換性は未検証。READMEに記載された動作・効果は作者の説明であり、独立した実機検証ではない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135205606676115805"]
fetched_at: "2026-12-22T03:42:13.583120+00:00"
---

# 小澜 · DuplexVoice

## 出来ること

- READMEによると、Apple Silicon Mac 上で、回答を再生しながら音声を聞く中国語音声アシスタントの試作。再生中に「嗯嗯」と話すと続行し、「停一下」または別の質問で中断できると説明されている。SwiftUIとAVAudioEngineが音声の収録、システム音声処理（エコーキャンセルを含む）、中断可能な再生を担当し、音声認識・話者交替判断・9種類の音声合成はローカルで行う。DeepSeekを有効にした場合、確認済みテキストと直近最大16件の文脈をクラウドへ送る。

## 目的・背景

- 音声対話で相手の発話が終わるまで待たず、相づちや割り込みをできるようにするデスクトップ試作。READMEでは、手動で継続リスニングを開始する方式で、ウェイクワード、ツール実行、長期記憶はないとしている。

## 依存関係

- README記載: Swiftツールチェーン、Git、uv、Python 3.12が必要。初回実行時にHugging Faceから約4.25 GBのモデルをダウンロードする。既定のJev-Tinyモデル重みはCC BY-NC-SA 4.0の非商用条項が適用される。リポジトリ独自コードはMITライセンス。

## 実行条件

- README記載のテスト環境はApple M2、16 GBユニファイドメモリ、macOS 26.6.2。現在の依存パッケージはmacOS 26のバイナリパッケージを使用しており、より古いmacOSとの互換性は未検証。アプリ実行中はプロジェクトディレクトリとPython環境、モデルを保持する必要がある。DeepSeek利用時はAPIキーが必要で、クラウド呼び出しには費用が発生する可能性がある。

対応言語: 音声対話は中国語向けと説明され、Qwen3-ASRは普通話を主対象としている。（出典: https://github.com/limit-coding/DuplexVoice）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/limit-coding/DuplexVoice.git`、`cd DuplexVoice`、`uv venv --python 3.12`、`uv pip install -r requirements.txt`、`.venv/bin/python download.py`、`./build.sh` の順に実行し、`open "$HOME/Applications/小澜.app"` で起動する。初回は約4.25 GBのモデルを取得する。試用は音色を選んで「试听」、続いて「开始试音」を押してマイクを許可する。ローカル試音は入力を復唱する。クラウド回答を使う場合は「启用智能对话」で端末の`DEEPSEEK_API_KEY`利用またはAPIキー入力を設定し、「开始对话」を押す。

## 変更履歴

- 2026-12-22: 初回登録
