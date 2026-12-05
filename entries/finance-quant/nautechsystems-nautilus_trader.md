---
name: "NautilusTrader"
genre: "finance-quant"
url: "https://github.com/nautechsystems/nautilus_trader"
repo: "nautechsystems/nautilus_trader"
license: "LGPL-3.0"
stars: 31755
language: "Rust"
created: "2018-06-25"
updated: "2026-11-23"
forks: 4337
open_issues: 127
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 327934
archived: false
flags: ["unverified"]
risk_notes: "ライブ取引では、会場・通信・タイミング・永続化・外部操作・照合の挙動をシミュレーションで再現できない場合があるとREADMEに記載。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/foodloss_otoko/status/2124556410143019415"]
fetched_at: "2026-11-23T12:24:00.482571+00:00"
---

# NautilusTrader

> 出典の確認日時: 2026-11-23 12:23 UTC ～ 2026-11-23 12:24 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、複数の取引所・金融商品を扱うイベント駆動型システムを構築できる。履歴の気配値、約定、バー、板データなどを使うバックテスト、複数会場をまたぐ戦略、ライブ実行向けのアダプターを備える。RustのコアとPythonの制御面を組み合わせられ、戦略はRustのみでも記述できる。

## 目的・背景

- READMEでは、研究時のPythonによる戦略と本番用のイベント駆動システムを別々に実装する課題に対し、研究からライブ実行まで共通のアーキテクチャと戦略実装を使うことを目的として説明している。ライブ取引特有の会場・通信・タイミング等の挙動はシミュレーションで再現されない場合がある。

## 依存関係

- Rustネイティブのコアを持ち、PythonバインディングにはPyO3を使用。READMEでは非同期ネットワークにtokio、アロケーターにmimallocを挙げている。

## 実行条件

- README記載の対応環境はLinux x86_64/ARM64、macOS ARM64、Windows x86_64。表記された要件はRust 1.100.0、Python 3.13–3.15。事前ビルド済みwheelのインストールにはRustツールチェーン不要と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEによると、事前ビルド済みwheelを利用する場合はRustツールチェーンなしでインストールできる。具体的なインストールコマンドや戦略の起動手順は、ここで確認できたREADME抜粋には含まれていない。

## 変更履歴

- 2026-12-05: 初回登録
