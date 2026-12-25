---
name: "Sirocco-ASR-v1"
genre: "tts-audio"
url: "https://huggingface.co/AI71ai/Sirocco-ASR-v1"
model: "AI71ai/Sirocco-ASR-v1"
license: "cc-by-nc-4.0"
downloads: 6446
likes: 31
created: "2026-11-23"
updated: "2026-12-09"
flags: []
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/ai71official/status/2133658540321743289"]
fetched_at: "2026-12-25T02:01:27Z"
---

# Sirocco-ASR-v1

## 出来ること

- 録音されたアラビア語を句読点付きテキストに変換する。単語タイムスタンプ、信頼度スコア、数字表記、外国語のラテン文字表記を指定できる。話者分離、翻訳、ライブストリーミングは対象外。作者は6テストセット平均WER 19.35%、CER 6.91%と報告している。長い無音・雑音から存在しない語が生成される場合があり、短い音声やマグレブ方言でも誤りが増えると説明している。信頼度は正解確率ではない。

## 目的・背景

- 標準アラビア語や方言の録音を字幕、会議記録、放送アーカイブなどに利用するための音声認識モデル。Cohereの音声認識モデルを追加学習し、CTCヘッドを備えたエンコーダー・デコーダーで文字起こし候補を評価する構成。評価値は配布者の報告。

## 収録ファイル

- model.safetensors（約4.3 GB）、modeling_hybrid.py（モデルとtranscribe）、pipeline_hybrid.py、server.py、handler.py、requirements.txt、ライセンス文書を収録。配布物はCC BY-NC 4.0で、帰属表示付きの非商用利用が対象。商用利用はcontact@ai71.aiへ問い合わせる。基盤モデルのApache 2.0ライセンスは追加学習済み配布物全体の商用利用許諾を意味しない。

## 実行条件

- 公式カードの確認環境はPython 3.12、PyTorch 2.11、Transformers 5.14.1および5.23.0。torch、transformers、librosa、soundfile、juliusを使用。GPU推奨。CPUではdtype=torch.float32を指定し、CUDAへの移動を省く。16 kHzモノラルを基準とし、他のサンプルレートは変換される。35秒を超える録音では簡易デコーダーが使われる。trust_remote_code=Trueは配布コードを実行するため、利用前に対象ファイルを確認する。

対応言語: 音声認識の対象は現代標準アラビア語と湾岸・エジプト・レバント・マグレブ・イエメン・イラクの方言群。イラク方言の個別評価はない。アラビア語中の英語・フランス語の語にも言及。英語・フランス語単独の認識を対象とする記載はない。（出典: https://huggingface.co/AI71ai/Sirocco-ASR-v1）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式手順ではpip install torch "transformers==5.14.1" librosa soundfile juliusで依存関係を導入する。AutoModelForSpeechSeq2Seq.from_pretrained("AI71ai/Sirocco-ASR-v1", trust_remote_code=True).to("cuda")で読み込み、model.transcribe("audio.wav")で文字起こしする。word_timestamps=True、confidence=Trueで単語時刻とスコアを取得できる。長い録音は無音で35秒以下に分割してリストで渡す方法を作者が推奨。複数ファイルでpipelineの時刻・信頼度オプションを使う場合はbatch_size=1とする。

## 変更履歴

- 2026-12-25: 初回登録
