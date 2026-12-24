---
name: "AI Maid K2-3481 Multilingual"
genre: "tts-audio"
url: "https://huggingface.co/uezo/maid-k2-3481-multilingual"
model: "uezo/maid-k2-3481-multilingual"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルと学習データはApache-2.0と記載されていますが、CMU ARCTIC由来の英語プロンプトと該当する学習リスト内の行は元ライセンスに従います。再配布時はNOTICEの保持も必要です。作者は英語・中国語の学習音声を未確認と記載しており、読み誤り等が含まれる可能性があります。"
downloads: 0
likes: 9
created: "2026-11-17"
updated: "2026-11-17"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Aruc_N/status/2123254845687955903"]
fetched_at: "2026-12-24T14:22:15.338020+00:00"
---

# AI Maid K2-3481 Multilingual

## 出来ること

- 日本語・英語・中国語のテキスト音声合成用モデル。作者はStyle-Bert-VITS2 2.7.0の通常版向けと説明しています。

## 目的・背景

- AI Maid用に設計された合成音声で、作者は実在人物の声を模倣していないと説明しています。

## 収録ファイル

- モデル重みと設定、学習用リスト、学習音声4,655件、元テキストコーパス、合成サンプルを収録。作者によると日本語1,323件、英語1,732件、中国語1,600件です。

## 実行条件

- 作者の説明ではStyle-Bert-VITS2 2.7.0通常版を使用します。モデルは事前学習済みStyle-Bert-VITS2-1.0-baseを基にしています。

対応言語: 音声合成の入力テキスト: 日本語、英語、標準中国語（Mandarin Chinese）。作者記載。（出典: https://huggingface.co/uezo/maid-k2-3481-multilingual）
日本語対応: 対応。Style-Bert-VITS2モデルの音声合成入力として日本語を含む。作者は日本語学習音声を全件聴取確認したと記載。（出典: https://huggingface.co/uezo/maid-k2-3481-multilingual）

## 使い方

- 作者の案内では、`model_assets/maid-k2-3481-multilingual/`をStyle-Bert-VITS2の`model_assets/`へコピーし、入力テキストの言語を選択します。

## 変更履歴

- 2026-12-24: 初回登録
