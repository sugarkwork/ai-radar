---
name: "FA-Bench"
genre: "eval"
url: "https://github.com/olewave/fa-bench"
repo: "olewave/fa-bench"
license: "Apache-2.0"
stars: 36
language: "Python"
created: "2026-08-17"
updated: "2026-12-26"
forks: 9
open_issues: 4
commits_30d: 30
commit_cadence: "daily"
commits_90d: 46
size_kb: 1375
archived: false
flags: ["unverified"]
risk_notes: "投稿に記載されたGemini Transcribe 1の順位・スコア・比較値は、添付READMEでは確認できず独立検証していない。READMEのベンチマーク基準は英語のTIMITとBuckeyeに基づく。公開数値の再現にはライセンス対象データと各システム固有の導入手順が必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/weiwchu/status/2131160029957165315"]
fetched_at: "2026-12-27T23:12:22.969202+00:00"
---

# FA-Bench

## 出来ること

- 音声の単語・音素境界のタイムスタンプ精度と、ノイズ条件下での精度変化を評価する。参照トランスクリプトを与える強制アライナーと、独自に単語を認識するタイムスタンプ付きASRを別トラックで採点する。

## 目的・背景

- 手作業で境界を付けた英語音声コーパスTIMITとBuckeyeを参照し、クリーン音声とreverb・noise・music・babbleの4条件で評価する。READMEは新規アノテーションを行わず、既存の注釈時刻を使用すると説明している。

## 依存関係

- READMEの導入例はPython 3.12の仮想環境、uv、`uv pip install -e ".[test]"`を使用する。各評価システムは個別のrecipeでそれぞれの環境へ導入する。

## 実行条件

- Python 3.11以上。`fabench selftest`と`fabench gates`はライセンス対象データなしで実行できるとREADMEに記載。公開結果の再現にはリポジトリのデータ定義・システムrecipeに加え、対象コーパスの準備が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、仮想環境を作成して`uv pip install -e ".[test]"`を実行し、`fabench selftest`と`fabench gates`で基本経路を確認する。評価は`fabench init`でコーパスの場所を設定し、`fabench prepare`で条件別音声を準備、`fabench run --config <cell>.yaml`でシステムを実行、`fabench score --config <cell>.yaml`で保存済み出力を採点する。

## 変更履歴

- 2026-12-27: 初回登録
