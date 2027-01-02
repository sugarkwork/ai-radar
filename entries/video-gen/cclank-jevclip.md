---
name: "jevclip"
genre: "video-gen"
url: "https://github.com/cclank/jevclip"
repo: "cclank/jevclip"
license: "MIT"
stars: 47
language: "Python"
created: "2026-09-24"
updated: "2026-09-24"
forks: 6
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1738
archived: false
flags: ["unverified"]
risk_notes: "READMEの精度や処理結果に関する記述は作者による報告です。合成デモは中国語の模擬口播12区間を使ったもので、実動画での有効性や再現性は独立確認されていません。入力言語の対応範囲もREADMEからは確認できません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2138991298380009787"]
fetched_at: "2027-01-02T07:12:07.810372+00:00"
---

# jevclip

## 出来ること

- 字幕・文字稿を区間に分け、Jevで内容の種類、情報密度、誇張表現、文脈からの独立性、任意の注目点との関連を判定します。判定に基づき、最大180秒のハイライト動画と、不要と判断した区間だけを削る動画を生成できます。レポートには要約、原文抜粋、区間ごとの判定理由と時間が含まれます。字幕のみ、または時間情報のない文字稿にも対応しますが、時間情報のない文字稿からは動画を編集しません。

## 目的・背景

- 長い動画から価値のある区間を探す作業を支援し、判定理由や原動画内の位置をレポートでたどれるようにするツールです。READMEでは、要約の引用先区間をプログラムで照合し、数字や英語名の不一致候補に印を付ける仕組みも説明されています。

## 依存関係

- Python標準ライブラリで処理し、動画編集にはffmpegが必要です。区間判定にはTypeSafeのAPIキーが必要です。要約モデルは任意で、READMEではOpenAI互換のモデルインターフェースを使うと説明されています。

## 実行条件

- README記載の対応OSはmacOSとLinux、Pythonは3.9以上です。動画入力には同名のSRT、WebVTT、whisper.cpp JSONなどの字幕・文字稿を用意します。時間情報のないTXT/MDは要約や判定に使えますが、動画の切り出しには使えません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、uvとffmpegを用意し、`git clone https://github.com/cclank/jevclip.git`、`cd jevclip`、`uv tool install .` の順にインストールするものです。環境変数 `TYPESAFE_API_KEY` を設定し、動画の隣に同名字幕を置いて `jevclip run 動画.mp4` を実行します。出力先の `jevclip-out/` にレポートと生成動画が保存されます。

## 変更履歴

- 2027-01-02: 初回登録
