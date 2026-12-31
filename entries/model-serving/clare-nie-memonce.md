---
name: "MemOnce"
genre: "model-serving"
url: "https://github.com/Clare-Nie/MemOnce"
repo: "Clare-Nie/MemOnce"
license: "Apache-2.0"
stars: 48
language: "Python"
created: "2026-11-11"
updated: "2026-11-27"
forks: 4
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 34
size_kb: 4515
archived: false
flags: ["unverified"]
risk_notes: "1M contextでの性能値や比較結果はREADMEの報告であり、独立実測として確認していない。実行条件の詳細はREADME抜粋から確認できず、対応言語も不明。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2125862119853953492"]
fetched_at: "2026-12-31T00:45:05.543776+00:00"
---

# MemOnce

## 出来ること

- 長文脈言語モデル向けのメモリ構成を実装し、チェックポイントとベースのQwen3.5-4Bを使った推論を行う。READMEにはJSONL入力によるバッチ推論と組み込みデモの手順がある。

## 目的・背景

- READMEでは、TransformerのKVキャッシュが長い会話で大きくなる問題と、固定サイズ状態に圧縮する方式で情報損失が生じる問題を背景としている。MemOnceは末尾の隠れ状態の一部をコンパクトなメモリとして保持し、必要時に読み出す設計と説明されている。

## 依存関係

- 用途別にrequirements/posttraining.txtとrequirements/pretraining.txtをインストールする手順がある。READMEはQwen3.5のpost-trainingにtransformers >= 5.0が必要と記載。依存パッケージの全一覧はここで確認できない。

## 実行条件

- 推論手順ではQwen3.5-4BのベースモデルとMemOnceチェックポイントを指定する。README記載のチェックポイントは264 MBで、学習済みパラメータ約71Mを含む。OS、必要GPU、メモリ量などの条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 推論・post-training用依存関係を `pip install -r requirements/posttraining.txt` で導入する。2. `hf download ClareNie/MemOnce --local-dir model` でチェックポイントを取得する。3. `eval/post-training` に移動し、`BASE`にQwen3.5-4Bのパス、`CKPT`にチェックポイントのパスを設定する。4. `python inference.py --base-model "$BASE" --checkpoint "$CKPT" --self-test` で自己テストを実行する。独自JSONLは `--input` と `--output` で指定できる。

## 変更履歴

- 2026-12-31: 初回登録
