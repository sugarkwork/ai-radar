---
name: "SOV-Omni-1-Mini"
genre: "tts-audio"
url: "https://huggingface.co/salesforce-sovereign-intelligence/SOV-Omni-1-Mini"
model: "salesforce-sovereign-intelligence/SOV-Omni-1-Mini"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "音声学習データと対応言語は英語のみ。音声は生成せず、応答の読み上げには別途TTSが必要。公式資料のベンチマーク値は作者が掲載した結果であり、ここで独立検証していない。掲載手順の実用性・再現性も未確認。"
downloads: 1285
likes: 159
created: "2026-11-30"
updated: "2026-12-02"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/DailyAITechNews/status/2130100301310930963"]
fetched_at: "2027-01-02T06:36:18.515524+00:00"
---

# SOV-Omni-1-Mini

## 出来ること

- 音声とテキストの会話文脈を入力し、応答テキストまたは構造化されたツール呼び出しを出力する。公式モデルカードには、vLLMまたはHugging Face Transformersでの推論例と、VADで発話ターンを区切ってモデルへ渡し、返答を任意のTTSへ接続する音声エージェント用cookbookがある。モデル自体は音声を生成しない。

## 目的・背景

- 音声認識結果を別の言語モデルへ渡すカスケード方式ではなく、音声入力と推論を一つのモデルで扱う構成としてSalesforceが公開。音声を使ったツール実行や複数ターンのエージェント構築を想定している。ベンチマーク成績はSalesforceのモデルカードおよび告知記事に記載された作者側の報告で、独立実測ではない。

## 収録ファイル

- モデル重みのほか、モデルカードが案内する配布内容には音声エージェント用cookbookとreasoning routerが含まれる。

## 実行条件

- モデルカード記載の構成は31.4Bパラメータ、BF16、32kコンテキスト。重みはBF16で62.8 GBとされ、32kコンテキストでKV cacheの余裕を含めて単一の80 GB NVIDIA H100またはH200を推奨。16 kHz音声入力。推論フレームワークはvLLMまたはHugging Face Transformers。

対応言語: 音声対応は英語。公式モデルカードは音声学習データが英語のみと説明している。（出典: https://huggingface.co/salesforce-sovereign-intelligence/SOV-Omni-1-Mini）
日本語対応: 日本語音声への対応は公式資料で確認できず、英語以外の音声対応は不明。（出典: https://huggingface.co/salesforce-sovereign-intelligence/SOV-Omni-1-Mini）

## 使い方

- モデルカードの例では、vLLMでモデルをserveし、16 kHzの音声ターン、system prompt、ツール定義、会話履歴を送って応答テキストまたはツール呼び出しを受け取る。cookbookでは配布ファイルを取得し、依存パッケージを導入してvoice_agent.pyを実行する例を掲載。マイク入力のほか、音声ファイル入力とpush-to-talkの手順もある。実行・再現性は未確認。

## 変更履歴

- 2027-01-02: 初回登録
