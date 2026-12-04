---
name: "ModelAudit"
genre: "other"
url: "https://github.com/promptfoo/modelaudit"
repo: "promptfoo/modelaudit"
flags: ["unverified"]
risk_notes: "スキャン結果やエラーには元の認証情報が含まれることがあり、JSONやSARIFなどの出力にも残る場合がある。既存の出力ファイルを再利用する場合は閲覧権限を確認する。"
stars: 97
forks: 23
open_issues: 10
size_kb: 36021
language: "Python"
created: "2025-03-07"
updated: "2026-11-28"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/studio_yebisu/status/2126705068410011996"]
fetched_at: "2026-11-28T22:36:12.915696+00:00"
---

# ModelAudit

## 出来ること

- モデルファイルをロード、デシリアライズ、実行せずに静的スキャンし、危険なコード実行の試み、潜在的なバックドア指標、埋め込み秘密情報、ネットワーク指標、アーカイブの問題などを検出する。READMEではPickle、PyTorch、SafeTensors、ONNX、TensorFlow、Keras、GGUF、アーカイブ、設定ファイルなど40以上のスキャナーを説明している。JSON・SARIF出力、厳格モード、終了コード、スキャナー選択にも対応すると記載されている。

## 目的・背景

- 信頼できないレジストリから取得したモデルをCI経由で本番環境に持ち込む際のリスクを調べるための静的スキャナー。READMEによれば、通常のSASTツールでは扱わないPickle opcode、HDF5のグループ構造、ONNXグラフ、TensorFlow SavedModelの署名なども検査対象にする。検出内容は危険の兆候であり、モデルの安全性を保証するものではない。

## 依存関係

- READMEのQuick Startでは `pip install "modelaudit[all]"` を案内している。ネイティブRustのPickleエンジンを同梱する関連パッケージとして `modelaudit-picklescan` に言及している。

## 実行条件

- READMEでは標準CPython 3.10〜3.15が必要とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install "modelaudit[all]"` でインストールし、`modelaudit model.pkl` または `modelaudit ./models/` でスキャンする。CI向けにJSONへ出力する例は `modelaudit model.pkl --format json --output results.json`。POSIXでは新規の `--output` と `--sbom` ファイルに所有者のみの権限（0600またはそれ以上に制限）を設定するとREADMEにある。

## 変更履歴

- 2026-12-04: 初回登録
