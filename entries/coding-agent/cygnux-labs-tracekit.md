---
name: "Tracekit"
genre: "coding-agent"
url: "https://github.com/Cygnux-Labs/Tracekit"
repo: "Cygnux-Labs/Tracekit"
license: "MIT"
stars: 1010
language: "Python"
created: "2026-09-26"
updated: "2026-12-30"
forks: 181
open_issues: 115
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 114609
archived: false
flags: ["unverified"]
risk_notes: "READMEにある攻撃検出率、遮断数、遅延値などは作者の報告で、独立した実測として確認していない。提示されたREADME本文が途中で切れているため、必須項目の一部（依存関係、対応環境、更新日等）は確認できない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/RoundtableSpace/status/2126432123951222849"]
fetched_at: "2027-01-01T23:49:29.024346+00:00"
---

# Tracekit

## 出来ること

- READMEによると、TracekitはAIエージェントのツール呼び出しを実行前に許可・拒否・人の承認待ちにし、各呼び出し・判定・結果を署名付きハッシュチェーンへ記録する。実行記録を`.tkb`ファイルとして出力し、オフライン検証で変更箇所を示すとしている。Claude Codeなどのセッションを監査するコマンドや、デモ実行手順も掲載されている。

## 目的・背景

- エージェント自身や書き込み権限を持つ主体が通常のログを変更できる問題に対し、エージェントから到達できない署名プロセスに記録を保持して、実行内容の検証可能性を提供することを目的としてREADMEで説明している。

## 依存関係

- READMEの抜粋から必要な依存関係の全体は確認できない。README記載の実行例では`uvx`を使い、uvがない場合の代替として`pip install tracekit-ai`を案内している。

## 実行条件

- READMEには`uvx --from tracekit-ai tracekit demo --server`によるデモ実行例がある。実行環境の対応範囲や必要バージョンは、提供されたREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のデモは`uvx --from tracekit-ai tracekit demo --server`で実行する。uvがない場合は`pip install tracekit-ai`の後に`tracekit demo --server`を実行する。

## 変更履歴

- 2027-01-02: 初回登録
