---
name: "MOSS-TTS-Nano 100M"
genre: "tts-audio"
url: "https://huggingface.co/OpenMOSS-Team/MOSS-TTS-Nano-100M"
model: "OpenMOSS-Team/MOSS-TTS-Nano-100M"
license: "apache-2.0"
downloads: 54754
likes: 258
created: "2026-04-02"
updated: "2026-11-28"
flags: []
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/LUMOSNET/status/2133182295670440408"]
fetched_at: "2026-12-25T23:33:10Z"
---

# MOSS-TTS-Nano 100M

## 出来ること

- テキストから音声を生成する多言語TTSモデル。作者の説明では、音声出力は48 kHz・2チャンネルで、ストリーミング生成、参照音声による音声クローン、長文入力に対応します。

## 目的・背景

- 作者は、約1億パラメータの小型モデルとして、GPUなしのCPU実行やローカルデモ、軽量な組み込みを想定していると説明しています。4コアCPUでのストリーミング生成もREADME記載の作者説明で、独立実測値ではありません。

## 収録ファイル

- モデル重みはHugging Faceの配布ページにあります。実行コード、README、requirements.txt、LICENSEは作者のGitHubリポジトリで公開されています。

## 実行条件

- 公式READMEはPython 3.12のConda環境を例示し、リポジトリ取得後に `pip install -r requirements.txt` と `pip install -e .` を行う手順を掲載しています。依存関係の導入でWeTextProcessingまたはpyniniが失敗する場合の対処もREADMEに記載されています。GPUなしでのCPU実行を作者は案内しています。

対応言語: 作者のモデルカードと公式READMEは、中国語、英語、ドイツ語、スペイン語、フランス語、日本語、イタリア語、ハンガリー語、韓国語、ロシア語、ペルシア語、アラビア語、ポーランド語、ポルトガル語、チェコ語、デンマーク語、スウェーデン語、ギリシャ語、トルコ語の20言語を対応言語として掲載。（出典: https://huggingface.co/OpenMOSS-Team/MOSS-TTS-Nano-100M）
日本語対応: 作者のモデルカードと公式READMEの対応言語一覧に日本語（Japanese, ja）を掲載。（出典: https://huggingface.co/OpenMOSS-Team/MOSS-TTS-Nano-100M）

## 使い方

- 公式READMEの例では、リポジトリを取得して依存関係を導入した後、`python infer.py --prompt-audio-path assets/audio/zh_1.wav --text "..."` を実行し、参照音声と生成する文章を指定します。既定の出力先は `generated_audio/infer_output.wav` と記載されています。READMEにはローカルWebデモとCLIの手順もあります。これらは作者が提示する手順で、ここでは実機再現を確認していません。

## 変更履歴

- 2026-12-25: 初回登録
