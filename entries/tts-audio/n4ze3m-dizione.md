---
name: "dizione"
genre: "tts-audio"
url: "https://github.com/n4ze3m/dizione"
repo: "n4ze3m/dizione"
license: "Apache-2.0"
stars: 24
language: "Python"
created: "2026-11-14"
updated: "2026-11-16"
forks: 2
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 144
archived: false
flags: ["unverified"]
risk_notes: "米語のみ対応。READMEの説明では未知語は約3語に1語で誤り、外国人名で特に誤りやすい。README記載の処理速度・機能は作者の説明で、独立実測ではない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122271255499776090"]
fetched_at: "2026-12-21T21:10:35.118420+00:00"
---

# dizione

## 出来ること

- 英語テキストを音素列に変換する、tiny-voca音声合成モデルのフロントエンド。数値・日付・金額・単位・略語・チャット語の読み上げ、文脈に応じた同形異音語の処理、辞書にない単語の推定、単語ごとの発音上書きに対応するとREADMEに記載。作者の説明では約4,400文/秒。

## 目的・背景

- tiny-vocaの音声合成モデルへ渡す英語テキストを音素化するためのライブラリ。

## 依存関係

- READMEの説明ではNumPyのみ。利用時はtiny-vocaの配布物からphonemizerデータを取得してDIZIONE_DATAに設定する手順が示されている。

## 実行条件

- Python。対応言語は米語のみ。README記載の未知語推定は約3語に1語で誤り、外国人名で特に誤りやすい。データ構築は4 CPUコアで約90分との説明。

対応言語: 音素化対象は米語英語のみ。（出典: https://github.com/n4ze3m/dizione）
日本語対応: 日本語への対応はREADMEで確認できない。入力音声の認識や音声合成ではなく、英語テキストの音素化を行う。（出典: https://github.com/n4ze3m/dizione）

## 最短手順

- README記載の手順: `pip install git+https://github.com/n4ze3m/dizione`、`hf download n4ze3m/tiny-voca --include "phonemizer/*" --local-dir tiny-voca`、`export DIZIONE_DATA=tiny-voca/phonemizer`。CLI例: `python -m dizione --words "Dr. Patel paid $12.99 on 3/14."`。Pythonでは`dizione.phonemize("I read the book you read yesterday.")`を呼び出す。

## 変更履歴

- 2026-12-22: 初回登録
