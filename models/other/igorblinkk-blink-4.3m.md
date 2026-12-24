---
name: "Blink-4.3M"
genre: "other"
url: "https://huggingface.co/Igorblinkk/Blink-4.3M"
model: "Igorblinkk/Blink-4.3M"
license: "other"
downloads: 0
likes: 289
created: "2026-12-16"
updated: "2026-12-16"
flags: ["unverified"]
risk_notes: "ライセンス表示はproprietaryですが、利用条件の詳細は確認できません。ページにはDownloads are not trackedとあり、downloadsの値0は実ダウンロード数を示すものではありません。検出漏れの可能性もREADMEに記載されています。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2133789861094080707"]
fetched_at: "2026-12-24T10:44:57.024888+00:00"
---

# Blink-4.3M

## 出来ること

- 配布元は、ライブ配信や画面共有の映像フレームからパスワード、配信キー、ログインコード、住所などの機微なテキストを検出し、画面上の文脈やレイアウトを使って通常のテキストと区別する小型ビジョンモデルと説明しています。配布元によれば動画は端末内に留まります。検出漏れがあり得ることも明記されています。

## 目的・背景

- ライブ配信や画面共有中に映り込む機微情報を、端末上で検出する用途として公開されています。

## 収録ファイル

- READMEによると、承認後のダウンロードにはONNXモデル4個、packed line model、チェックサムマニフェストが含まれます。OBSランタイムは別途必要です。リポジトリのファイル一覧ではmodelsディレクトリ、README.md、manifest.jsonを確認できます。

## 実行条件

- Hugging Face上でアクセス申請し、承認後にサインインして重みを取得する必要があります。配布元はApple M5 ProとCore MLを使った計測例を掲載していますが、これは作者の報告であり独立検証ではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元の手順は、アクセス承認後に `hf auth login` を実行し、`hf download Igorblinkk/Blink-4.3M --local-dir ./blink` で取得するものです。OBSランタイムは別途用意します。

## 変更履歴

- 2026-12-24: 初回登録
