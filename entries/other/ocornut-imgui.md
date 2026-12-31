---
name: "Dear ImGui"
genre: "other"
url: "https://github.com/ocornut/imgui"
repo: "ocornut/imgui"
license: "MIT"
language: "C++"
archived: false
flags: ["unverified"]
risk_notes: "投稿にある回避窓・ダメージ・フレーム数の調整が、Dear ImGuiでどのように実装されたかは公式READMEから確認できない。"
stars: 77695
forks: 12082
open_issues: 1208
size_kb: 137787
created: "2014-07-21"
updated: "2026-12-23"
commits_30d: 72
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138515499386331184"]
fetched_at: "2026-12-31T08:27:39.037338+00:00"
---

# Dear ImGui

## 出来ること

- C++アプリに組み込めるGUIライブラリ。ゲームエンジン内のツールやデバッグ用UIを作れ、実行中の変数調整にも利用できる。投稿者は戦闘中の回避窓・ダメージ・フレーム数の調整に使ったと述べているが、その個別実装はREADMEでは確認できない。

## 目的・背景

- 公式READMEでは、コンテンツ制作ツールや可視化・デバッグツールを素早く作る用途を掲げている。一般利用者向けUIに必要な機能をすべて備える設計ではなく、完全な国際化やアクセシビリティ機能はサポートしないと説明されている。

## 依存関係

- 公式READMEによると、ライブラリ本体は自己完結しており外部依存はない。描画にはアプリ側の統合が必要で、各種グラフィックスAPIや描画環境向けのバックエンドが用意されている。

## 実行条件

- C++アプリへの組み込みが前提。公式READMEは、ルートディレクトリのimgui*.cppとimgui*.hを既存プロジェクトに追加でき、特定のビルド手順は不要と説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例に沿って、ライブラリ本体と利用する描画バックエンドをアプリへ組み込み、メインループからImGuiのウィジェットを呼び出す。変数調整にはSliderFloatなどを使い、調整対象の値をアプリ側の状態へ接続する。

## 変更履歴

- 2026-12-31: 初回登録
