---
name: "VoiceBenchAI"
genre: "eval"
url: "https://github.com/divijkulkarni/VoiceBench-AI"
repo: "divijkulkarni/VoiceBench-AI"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-23"
updated: "2026-12-30"
forks: 1
open_issues: 0
commits_30d: 66
commit_cadence: "daily"
commits_90d: 66
size_kb: 4414
archived: false
flags: ["unverified"]
risk_notes: "README記載の評価結果・性能値は作者による報告で、独立実測ではない。ライブ利用にはクレジットが必要とREADMEに記載。依存パッケージと実行環境の詳細は確認できず。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/KulkarniDivij/status/2137462477491507434"]
fetched_at: "2027-01-01T23:25:36.570668+00:00"
---

# VoiceBenchAI

## 出来ること

- 音声の録音・アップロードと文字起こし評価、ノイズ・速度・帯域を変えた比較、保存済み事例の閲覧、音声合成と波形確認、翻訳経路の比較、結果のJSON・CSV・Markdown等への出力を行うとREADMEに記載。

## 目的・背景

- 文字起こしで単語が抜けると指示の意味が変わる場合や、同じ発話が異なる文字体系で出力されるとWER/CERの解釈に影響する問題を調べる目的。READMEは、基準テキストとの編集差分を示し、同一音声を制御した条件で再評価する構成を説明している。

## 依存関係

- README上でSarvamのSaaras、Bulbul、Mayura、Sarvam 105B、Prism、Dictate、Token Factory経由のGLM-5.3 Flashを利用すると記載。具体的なパッケージ依存関係はREADMEで確認できない。

## 実行条件

- README記載ではライブ評価は承認後に実行し、ライブリクエストはクレジットを使用する。保存済みデモはAPIクレジットなしで閲覧できる。ローカル実行に必要なOS、バージョン、依存関係はREADMEで確認できない。

対応言語: READMEはHindi、Marathi、Romanized speech、English code-mixingを対象として記載。音声認識・翻訳等の各機能での対応範囲はモデルや設定ごとに分けた完全な一覧としては確認できない。（出典: https://github.com/divijkulkarni/VoiceBench-AI）
日本語対応: 日本語の機能対応はREADMEで確認できない。（出典: https://github.com/divijkulkarni/VoiceBench-AI）

## 最短手順

- READMEのライブデモ手順では、保存済みデモを選び、V1の文字起こしと基準を比較し、S1でノイズ条件による差分を確認する。Hindi表記比較の再現手順として、WAVをアップロードしてclean条件を実行し、ResultsからImprove & retestを選び、他の条件と基準文を固定したまま言語設定だけを変更すると説明している。

## 変更履歴

- 2027-01-02: 初回登録
