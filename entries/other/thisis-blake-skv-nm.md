---
name: "SKV-NM: External Sparse Key-Value Neural Memory"
genre: "other"
url: "https://github.com/thisis-Blake/skv-nm"
flags: ["unverified"]
risk_notes: "README記載の性能・ベンチマーク値は独立検証していません。対応モデルや実行条件はREADMEの記載範囲に限られ、個別環境での再現性は未確認です。"
repo: "thisis-Blake/skv-nm"
stars: 7
forks: 0
open_issues: 0
size_kb: 1336
language: "C"
created: "2026-12-29"
updated: "2026-12-29"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/twryunosuke/status/2138109276359143489"]
fetched_at: "2027-01-02T05:40:59.136317+00:00"
---

# SKV-NM: External Sparse Key-Value Neural Memory

## 出来ること

- READMEによると、SKV-NMは4-bitの外部キー・バリューファクトバンクを固定済み言語モデルの中間層に接続し、登録済みエンティティと属性に関する質問で事実を注入する仕組みです。通常の質問は早期ゲートでメモリを閉じ、プロンプトトークンを使わずに動作すると説明されています。READMEは自由記述の物語文にはRAGを勧め、構造化事実や上書きルールを主な用途として挙げています。性能数値はリポジトリ作者の報告です。

## 目的・背景

- READMEでは、モデルのベース重みを変更せず、構造化事実を追加・切替できる外部メモリとして説明されています。注意点として、値はチェックポイント上層に依存し、別チェックポイントやモデル系列へ移す場合はテキストマニフェストから値を書き直す必要があると記載されています。

## 依存関係

- README記載の構成は、C99/OpenMPの`skv-engine`、Pythonバインディングと評価CLI、llama.cpp向けパッチです。llama.cpp連携のビルド手順は`integrations/llamacpp/README.md`を参照するよう案内されています。個々の依存パッケージのバージョンは、提示されたREADMEには記載されていません。

## 実行条件

- READMEはスタンドアロンエンジンにAVX2/AVX-512カーネルを記載し、llama.cpp連携についてCPU、CUDA 7B dense、35B sparse MoEを案内しています。特定モデルやGPUを含む実行例・結果はREADMEに記された範囲で、一般的な対応環境や再現性は確認できていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、`packages/skv-engine`で`make test`または`make asan`を実行し、Python評価CLIは`PYTHONPATH=packages/skv-engine/python python -m skv_eval --shard ... --trace ... --profile flagship --verify-shard --out-json ... --out-md ...`の形式で起動します。llama.cpp連携は`integrations/llamacpp/README.md`のパッチ適用とビルド手順を参照します。

## 変更履歴

- 2027-01-02: 初回登録
