---
name: "Numerologist Skills（你的赛博命理师）"
genre: "coding-agent"
url: "https://github.com/FANzR-arch/Numerologist_skills"
repo: "FANzR-arch/Numerologist_skills"
license: "MIT"
stars: 2360
language: "Python"
created: "2026-03-25"
updated: "2026-12-06"
forks: 382
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 19
size_kb: 185
archived: false
flags: ["unverified"]
risk_notes: "READMEは幻覚を減らすことを設計目的として述べているが、その効果や実用上の精度は独立検証されていない。日本語を含む機能別の対応言語、Pythonの必要バージョン、各requirementsの依存パッケージ詳細はREADMEから確認できない。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/ruyi3699/status/2122033641224093835"]
fetched_at: "2026-12-19T17:12:54.518839+00:00"
---

# Numerologist Skills（你的赛博命理师）

## 出来ること

- READMEによると、奇門遁甲は単事判断・择時・方位、紫微斗数は本命盤構造の解釈・宮位分析・大限流年、四柱八字は日主強弱・格局・十神・大運流年を扱う。各スキルには固定計算用のPython CLIがある。幻覚を減らすことはプロジェクトの設計目的として記載されているが、効果の独立検証はREADMEに示されていない。

## 目的・背景

- 伝統術数に関するAIスキルを監査・再利用・拡張しやすい工程モジュールに分け、排盤、流派の口径、手順、解釈過程におけるモデルの幻覚を減らすことを目指す。READMEは健康・法律・財務などの高リスク領域について、現実の専門的助言の代替にしない方針を示している。

## 依存関係

- 奇門遁甲・紫微斗数・四柱八字それぞれのscripts/requirements.txtから依存関係をインストールする手順がある。READMEには個別パッケージやバージョンの記載はない。

## 実行条件

- README記載の実行例はPython CLIを使用する。奇門遁甲は `pip install -r qimen-dunjia/scripts/requirements.txt` の後に `python qimen-dunjia/scripts/qimen_cli.py --input tmp/qimen_input.json --output tmp/qimen_output.json` を実行する。紫微斗数と八字にも各ディレクトリのrequirements.txtおよびCLIスクリプトを使う例がある。READMEにPythonのバージョン指定はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 奇門遁甲の固定計算例: `pip install -r qimen-dunjia/scripts/requirements.txt` を実行し、続けて `python qimen-dunjia/scripts/qimen_cli.py --input tmp/qimen_input.json --output tmp/qimen_output.json` を実行する。READMEには入力JSONの作成例は示されていない。

## 変更履歴

- 2026-12-19: 初回登録
