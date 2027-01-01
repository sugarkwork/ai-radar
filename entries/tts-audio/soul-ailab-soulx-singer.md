---
name: "SoulX-Singer"
genre: "tts-audio"
url: "https://github.com/Soul-AILab/SoulX-Singer"
repo: "Soul-AILab/SoulX-Singer"
license: "Apache-2.0"
stars: 1219
language: "Python"
created: "2026-02-06"
updated: "2026-12-28"
forks: 179
open_issues: 38
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 57958
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2137790971702079606"]
fetched_at: "2027-01-01T12:03:22.919051+00:00"
---

# SoulX-Singer

## 出来ること

- 公式READMEによると、SoulX-Singerは未知の歌手の歌声を生成するゼロショット歌声合成モデルで、F0メロディまたはMIDIノートによる制御に対応します。SoulX-Singer-SVCは歌声音声を別の歌手の声に変換し、歌詞やMIDIの書き起こしなしで音声から音声への変換を行うと説明されています。これらは作者による機能説明で、独立した性能検証を示すものではありません。

## 目的・背景

- 歌詞・音符から歌声を合成する用途と、既存の歌唱音声の声質を変換する用途を提供するプロジェクトです。公式READMEは、歌手の声質を言語・スタイル・編集した歌詞をまたいで保持する機能も掲げています。

## 依存関係

- README記載の推論環境はConda、Python 3.10、`requirements.txt`のパッケージを使用します。推論用のSVS・SVCモデルと前処理モデルはHugging Face Hubから取得する手順です。

## 実行条件

- READMEにはConda環境の作成、依存関係の導入、事前学習モデルの取得、`example/infer.sh`または`example/infer_svc.sh`による推論手順があります。SVSのデモでは前処理パイプラインが生成するメタデータが必要で、自動生成された歌詞・音符とのアラインメントは手修正を推奨すると記載されています。デスクトップアプリLoxi Singer StudioはmacOS、Windows、Linux向けとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、READMEの手順でPython 3.10のConda環境を作成して依存パッケージを導入します。Hugging Face HubからSoulX-Singerと前処理モデルを取得し、SVSは前処理後に`bash example/infer.sh`、SVCは`bash example/infer_svc.sh`を実行します。

## 変更履歴

- 2027-01-01: 初回登録
