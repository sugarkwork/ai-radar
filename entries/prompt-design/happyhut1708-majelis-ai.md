---
name: "Prompt Majelis AI"
genre: "prompt-design"
url: "https://github.com/happyhut1708/majelis-ai"
repo: "happyhut1708/majelis-ai"
flags: ["unverified"]
risk_notes: "ライセンスは確認できていません。READMEは構築用プロンプトを説明しており、アプリが記載どおり実装・動作することは未確認です。 GitHub APIでライセンスを確認できていません。"
stars: 37
forks: 6
open_issues: 0
size_kb: 29
language: "unknown"
created: "2026-11-23"
updated: "2026-11-29"
archived: false
license: "unknown"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/PapaHyungYT/status/2127066116594061507"]
fetched_at: "2026-11-30T08:36:44.051460+00:00"
---

# Prompt Majelis AI

## 出来ること

- READMEに記載された構築仕様では、所有者1人と7つの役割別AI席によるグループチャットアプリを作る。席ごとの固定ペルソナ、タスク要約、グループ間の作業と共有メモリ、チャットの柔軟な会話モードを指定している。モデル接続については、各席がアプリ内蔵モデルを使い、ゲートウェイ設定は保存のみとする仕様や、保存済みゲートウェイの「Tes Koneksi」ボタン、SSE形式を含む応答の解析要件も書かれている。これらはプロンプト内の仕様であり、実装済み機能の確認ではない。

## 目的・背景

- 複数の役割を持つAI席が協調する「Majelis AI」アプリを構築するためのプロンプト。READMEによると、先行する「Musehood」のプロンプトをもとに2026年11月22〜23日に開発され、11月29日に共有メモリ、画面デザイン、会話動作などが更新された。

## 依存関係

- READMEでは、各席はアプリ内蔵モデルを使い、外部ゲートウェイ/APIは利用しない仕様。ゲートウェイのBase URLとAPIキーは設定に保存するだけと説明されている。実装上の依存関係はREADMEから確認できない。

## 実行条件

- アプリの実行環境や必要なランタイム、セットアップ条件はREADMEに記載がなく、確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの構築用プロンプトに従ってアプリを作成する。指示内では、`(nama sendiri)`を自分の名前に置き換えるよう指定している。実際のビルド・起動手順は記載されていない。

## 変更履歴

- 2026-12-04: 初回登録
