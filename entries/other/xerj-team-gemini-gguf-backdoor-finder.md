---
name: "GGUF backdoor finder"
genre: "other"
url: "https://github.com/xerj-team/Gemini-gguf-backdoor-finder"
repo: "xerj-team/Gemini-gguf-backdoor-finder"
license: "MIT"
stars: 24
language: "Python"
created: "2026-12-29"
updated: "2026-12-29"
forks: 2
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 29
archived: false
flags: ["unverified"]
risk_notes: "スキャン速度や検出能力などの効果はREADMEの説明で、独立検証は未確認。READMEが説明するスキャナー本体のコードも今回の確認資料には含まれていないため、実装との一致は未確認。README自身も、重み内に学習された挙動などは検出できず、正常判定は安全の証明にならないと説明している。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/feruxmeme/status/2138273522850123887"]
fetched_at: "2026-12-30T14:30:03.591667+00:00"
---

# GGUF backdoor finder

## 出来ること

- READMEによると、GGUFファイルを実行せずに静的検査し、チャットテンプレート内の疑わしい記述、コンテナ構造の異常、テンソル後のデータなどを検出候補として表示する。終了コードは0（検出なし）、1（要確認）、2（HIGH検出）。READMEは、正常判定でもファイルの安全性は保証されず、重みに学習された挙動は検出できないと説明している。

## 目的・背景

- GGUFには重み以外にチャットテンプレートやメタデータが含まれ、テンプレートの不審な指示や不正なコンテナ構造などをファイル読込前に確認する用途としてREADMEが紹介している。

## 依存関係

- READMEには「One file, no dependencies」とある。

## 実行条件

- README記載の条件はPython 3.8以降。OSの指定はREADMEに見当たらない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`gguf_scan.py`を取得して `python3 gguf_scan.py model.gguf` を実行する。複数ファイルの確認例は `python3 gguf_scan.py -q models/*.gguf`。READMEは、取得したスクリプトを実行する前に出所と内容を確認するような独立した手順は示していない。

## 変更履歴

- 2026-12-30: 初回登録
