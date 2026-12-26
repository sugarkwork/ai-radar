---
name: "CPUだけで文字起こしできるAIモデル「Kanaria v1.0」を東大発ベンチャーのParakeetが公開したので使ってみた"
genre: "article"
url: "https://gigazine.net/news/20261215-parakeet-kanaria-asr-transcribe/"
published: "2026-12-15"
flags: []
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/tech_rem24/status/2133049718058217730"]
fetched_at: "2026-12-26T04:57:43.844844+00:00"
---

# CPUだけで文字起こしできるAIモデル「Kanaria v1.0」を東大発ベンチャーのParakeetが公開したので使ってみた

## テーマ

- Parakeetの日本語音声認識モデルKanaria v1.0を、speech.cppを使ってCPUのみでリアルタイム文字起こしする手順を紹介するレビュー記事。

## 著者の主張

- 記事では、WindowsでPowerShellからspeech.cppをインストールし、`speech serve --open --device cpu`で起動。画面のLiveから文字起こしモデルに`kanaria-v1.0`、区間認識モデルに`silero-vad`を選択してStartする手順を掲載しています。記事の筆者はノートPCのCPUで数秒の遅延を伴う文字起こしを試し、「バージョン1.0」が「バージョン十」と認識された以外は発話どおりだったと報告しています。これは記事筆者の試用報告です。

## 裏取り・注意点

- 記事自体に具体的な操作手順が掲載されており、Parakeetの公式モデル資料でもKanaria v1.0のCPU向けPython実行例、音声入力形式の前処理、モデルファイル構成とApache License 2.0を確認できます。Parakeetの作者記事は日本語ASRベンチマークの条件と数値を記載しています。記事のspeech.cpp実行結果は筆者の報告であり、今回独立に再現・測定したものではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [GIGAZINE記事](https://gigazine.net/news/20261215-parakeet-kanaria-asr-transcribe/)
[Parakeet公式モデル資料](https://huggingface.co/Parakeet-Inc/kanaria)
[Parakeet作者の技術記事](https://zenn.dev/parakeet_tech/articles/7f823ba46b11a0)

## 変更履歴

- 2026-12-26: 初回登録
