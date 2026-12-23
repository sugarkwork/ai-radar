---
name: "Ming-3.0-audio-flash"
genre: "tts-audio"
url: "https://huggingface.co/inclusionAI/Ming-3.0-audio-flash"
model: "inclusionAI/Ming-3.0-audio-flash"
license: "mit"
flags: ["unverified"]
risk_notes: "99.8%と世界1位は配布元が示すBig Bench Audioの結果で、現在の順位や独立再測定は未確認。比較結果はプロンプト、モデル版、評価手順に依存する。日本語対応は不明。直接推論ではtrust_remote_code=Trueを使用するため、実行前にコードの確認が必要。"
downloads: 1235
likes: 132
created: "2026-09-03"
updated: "2026-11-18"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/NFT_Chen/status/2122979881558679881"]
fetched_at: "2026-12-23T21:50:00Z"
---

# Ming-3.0-audio-flash

## 出来ること

- 音声とテキスト指示を入力し、文字起こし、音声内容への質問、環境音や音楽の理解を行う。Talkerを使う構成では音声応答も生成できると公式READMEは説明する。Flashは126B総パラメータ、推論ステップ当たり6.5Bを有効化するMoEモデル。

## 目的・背景

- 音声を直接扱う認識・推論・対話を一つのモデルで実現することを目的とする。配布元は非thinkingモードでBig Bench Audio 99.8%を報告している。音声全般の正答率を示す数値ではない。

## 収録ファイル

- Hugging Face配布には重みの分割ファイル、設定、トークナイザー、モデル実装、Talker関連資産が含まれる。公式GitHubには推論例、音声サンプル、起動スクリプト、GPU配置設定、依存関係ファイル、cookbookがある。

## 実行条件

- 公式例はLinux系のBashとPython仮想環境を使用。vLLM-OmniとSGLangではREADME指定の音声対応ブランチが必要。Flashの標準サーバー設定は4 GPUを使用し、80GB H800向けに128Kコンテキスト、max_num_seqs=1を設定。長い音声でメモリ不足になる場合は8 GPU用設定を案内している。Windowsネイティブ対応は不明。

対応言語: 公式READMEは音声認識の入力として中国語と英語、方言・アクセントを挙げる。音声合成の対応言語一覧は未確認。（出典: https://github.com/inclusionAI/Ming-3.0-audio-flash/blob/main/README.md）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式GitHubのREADMEに従い、hf downloadでinclusionAI/Ming-3.0-audio-flashを取得しMODEL_PATHを設定する。requirements-vllm-omni.txtを導入後、MING_OUTPUT_MODE=text ./scripts/serve_vllm_omni.sh "$MODEL_PATH"で起動する。examples/vllm_omni_audio_chat.pyで音声ファイルを指定し、文字起こしには--task asrを使う。音声応答はサーバーをMING_OUTPUT_MODE=audioで起動し、クライアントに--audio-responseと--output-audioを指定する。

## 変更履歴

- 2026-12-23: 初回登録
