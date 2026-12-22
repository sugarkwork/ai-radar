---
name: "GGUF Radar"
genre: "other"
url: "https://github.com/Root0ne/gguf-radar"
repo: "Root0ne/gguf-radar"
flags: ["unverified"]
risk_notes: "実用・再現性は未確認。READMEではHugging Faceのリモート検査は重みを取得せず、異常がなくてもINCOMPLETEとなる。元投稿の「洗浄」は同じ重みを保持したコピー作成として説明されており、安全性の保証は確認できない。"
stars: 1018
forks: 115
open_issues: 0
size_kb: 681
language: "Python"
created: "2026-11-27"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Chenfacai0/status/2134897907346383095"]
fetched_at: "2026-12-21T13:05:27.081140+00:00"
---

# GGUF Radar

## 出来ること

- READMEによると、モデルを実行せず、GGUF内の隠されたプログラムや改変されたチャットテンプレートを検査する。ローカルファイルとHugging Face上のモデルに対応し、Safetensors・PyTorchモデルのチャットテンプレートも検査する。GGUFのクリーンコピー作成、テンプレートの比較・抽出も提供する。

## 目的・背景

- 重みの末尾に隠されたプログラムや、利用者・エージェントにコマンド実行を誘導するテンプレートの検出を目的とする。READMEによれば、CLEANは全検査の完了を示し、INCOMPLETEは未検査部分がある状態を示す。リモート検査で異常が見つからなくても完全検査にはならない。

## 依存関係

- Python 3.10以上が必要。その他の依存パッケージは添付READMEに記載がない。コードはMIT、ロゴ・文書・YARAルールはCC BY 4.0。

## 実行条件

- Python 3.10以上。OS固有の対応条件はREADMEに記載がない。完全なファイル検査にはローカルのモデルファイルが必要。CIではCLEANが終了コード0、SUSPICIOUS・MALICIOUSが2、ERRORが1、INCOMPLETEが3。--accept-incomplete指定時はINCOMPLETEが0になる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入・検査例。
```bash
pip install gguf-radar
gguf-radar scan ./model.gguf
```
必要に応じてテンプレートを抽出する。
```bash
gguf-radar extract-template ./model.gguf template.txt
```
作者が示すコピー作成手順は `gguf-radar sanitize suspicious.gguf -o clean.gguf`。抽出自体は検査を行わない。

## 変更履歴

- 2026-12-22: 初回登録
