---
name: "FURU Voice Lens"
genre: "eval"
url: "https://github.com/FURUYAN1234/furu-voice-lens"
repo: "FURUYAN1234/furu-voice-lens"
license: "unknown"
stars: 0
language: "HTML"
created: "2026-12-15"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 106078
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスはunknown。READMEの提示範囲では配布物のライセンス条件を確認できないため、コードや素材の利用条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/FURUYAN123456/status/2132882219018727574"]
fetched_at: "2026-12-26T09:10:18.649332+00:00"
---

# FURU Voice Lens

## 出来ること

- 異なる台詞の2本の録音を比較し、CAM++とERes2NetV2の類似度を表示する。追加8試験で入力を変化させた場合の判定も確認できる。READMEは「Similarity is not the probability that the recordings belong to the same person.」と注意し、本人認証や人物特定の確度として扱わないよう説明している。

## 目的・背景

- 台詞が異なる録音同士を比較する用途。README掲載の合成音声サンプルは動作例であり、人間の声に対する正答率を測ったものではない。

## 依存関係

- README記載では、Windows版のソースからの構築にPython 3.10以上、起動にNode.js 22以上と最近のChromeを使用する。ブラウザー版は初回解析時にモデルなど約110 MBを取得し、GPT-6.3 Astra用のOpenAI APIキーと有料API利用残高が必要。

## 実行条件

- Web版はAPI設定でOpenAI APIキーを登録し、解析時に2本の音声をOpenAIへ送信する。Windows版はローカル比較が可能で、Astraを有効にしてAPI接続済みの場合は音声がOpenAIへ送信される。ローカル比較のみの場合は解析前にAstraのチェックを外す。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows版はソースZIPを展開し、Python 3.10以上で `python -X utf8 release.py` を実行してから `VoiceLens/start_app.bat` を開く。Web版はデモを開き、API設定で自身のOpenAI APIキーを接続し、サンプルを選んで解析する。

## 変更履歴

- 2026-12-26: 初回登録
