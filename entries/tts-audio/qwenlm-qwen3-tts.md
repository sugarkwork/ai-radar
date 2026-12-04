---
name: "Qwen3-TTS"
genre: "tts-audio"
url: "https://github.com/QwenLM/Qwen3-TTS"
repo: "QwenLM/Qwen3-TTS"
license: "Apache-2.0"
stars: 14722
language: "Python"
created: "2026-01-21"
updated: "2026-03-17"
forks: 1887
open_issues: 60
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 7042
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/RishuaVR/status/2126490119121289440"]
fetched_at: "2026-11-28T19:30:46.813928+00:00"
---

# Qwen3-TTS

## 出来ること

- READMEでは、自然言語の指示による音声生成、説明文からの声のデザイン、入力音声を使った声のクローン、ストリーミング生成を案内しています。公開モデル表では、VoiceDesign、CustomVoice、Baseの各モデルについて機能を説明しています。これらは配布者による説明で、独立した性能検証ではありません。

## 目的・背景

- Qwen3-TTSは音声生成向けモデル群です。READMEによると、Qwen3-TTS-Tokenizer-12Hzは入力音声をコード化し、音声に戻すTokenizerとして提供されています。

## 依存関係

- 手軽な利用方法として、隔離したPython環境への `qwen-tts` のインストールを案内しています。モデル重みはqwen-ttsまたはvLLMでモデル名を指定して読み込む際に自動ダウンロードされます。実行時にダウンロードできない環境向けに、ModelScopeまたはHugging Faceから事前取得する手順も記載されています。

## 実行条件

- READMEはPython 3.12の新規conda環境を作成し、`pip install -U qwen-tts` を実行する方法を示しています。GPU要件、必要メモリ、各モデルの実行環境要件は、提示されたREADME部分では確認できません。

対応言語: 公開モデル表では、VoiceDesign、CustomVoice、Baseの各モデルについて中国語、英語、日本語、韓国語、ドイツ語、フランス語、ロシア語、ポルトガル語、スペイン語、イタリア語を対応言語として記載。（出典: https://github.com/QwenLM/Qwen3-TTS）
日本語対応: README記載の公開モデル（VoiceDesign、CustomVoice、Base）は日本語を対応言語に含む。（出典: https://github.com/QwenLM/Qwen3-TTS）

## 最短手順

- README記載の手順は、`conda create -n qwen3-tts python=3.12 -y`、`conda activate qwen3-tts`、`pip install -U qwen-tts` の順です。その後、用途に合う公開モデルを読み込みます。モデル重みを実行時に取得できない場合は、ModelScopeまたはHugging FaceのCLIで先にダウンロードします。

## 変更履歴

- 2026-12-04: 初回登録
