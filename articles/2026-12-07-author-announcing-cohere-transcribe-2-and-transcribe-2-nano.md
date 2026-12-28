---
name: "Announcing Cohere Transcribe 2 and Transcribe 2 Nano"
genre: "article"
url: "https://docs.cohere.com/changelog/transcribe-2"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "Cohere APIの無料アクセスはレート制限付きと記載されていますが、具体的な上限やアカウント・APIキー・カードの要件はこの資料では確認できません。精度や処理速度の数値はCohereの説明であり、独立した実測ではありません。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/HigezoUb/status/2130443341913579845"]
fetched_at: "2026-12-28T22:06:52.366706+00:00"
---

# Announcing Cohere Transcribe 2 and Transcribe 2 Nano

## テーマ

- Cohere Transcribe 2とTranscribe 2 Nanoの公式発表。音声認識モデルの機能、API利用例、公開ウェイトの入手先を案内するChangelog記事。

## 著者の主張

- Cohereは、両モデルが14言語に対応し、単語ごとの開始・終了時刻を返せると説明しています。`language=auto`による自動言語判定、発話どおり／フィラー等を除いた文字起こしの切り替えも記載。記事中の対応言語一覧には日本語が含まれます。

## 裏取り・注意点

- この記事自体に、APIリクエスト例とモデル名、パラメーターが掲載されています。Cohere APIは実験向けの無料・レート制限付きアクセス、公開ウェイトはHugging Faceから取得でき、TransformersおよびvLLMで動作するとCohereは案内しています。精度・スループットの優位性はCohereによる説明で、独立検証は確認していません。無料枠の具体的な利用上限や登録要件は記事に記載されていません。

対応言語: Cohereの記載では、Transcribe 2とTranscribe 2 Nanoは英語、フランス語、ドイツ語、イタリア語、スペイン語、ポルトガル語、ギリシャ語、オランダ語、ポーランド語、中国語（標準中国語）、日本語、韓国語、ベトナム語、アラビア語に対応。（出典: https://docs.cohere.com/changelog/transcribe-2）
日本語対応: 音声認識の入力言語として日本語を含むとCohereが記載。対象モデルはTranscribe 2およびTranscribe 2 Nano。（出典: https://docs.cohere.com/changelog/transcribe-2）

## 出典

- Cohere公式Changelog「Announcing Cohere Transcribe 2 and Transcribe 2 Nano」

## 変更履歴

- 2026-12-28: 初回登録
