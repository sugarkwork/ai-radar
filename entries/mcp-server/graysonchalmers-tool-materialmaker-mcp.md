---
name: "Material Maker MCP"
genre: "mcp-server"
url: "https://github.com/graysonchalmers/Tool-MaterialMaker-MCP"
repo: "graysonchalmers/Tool-MaterialMaker-MCP"
license: "MIT"
stars: 13
language: "Python"
created: "2026-08-26"
updated: "2026-10-31"
forks: 7
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 78
size_kb: 65066
archived: false
flags: ["unverified"]
risk_notes: "READMEでは非常に初期の実験段階で、Windows上の特定のGodotビルドとMaterial Makerチェックアウトの1環境だけで検証済みと説明されています。macOS/Linuxでの実行経路は未テストで、作者は本番用途に依存しないよう案内しています。品質評価は作者の説明によるもので、独立評価ではありません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2133842207043903582"]
fetched_at: "2026-12-24T05:52:07.428046+00:00"
---

# Material Maker MCP

## 出来ること

- 自然言語の指示からMaterial Makerのノードグラフを作成し、Material Makerのノードカタログに照らして検証したうえで、Godotを使ってヘッドレスレンダリングします。albedo、normal、roughness/metallic、heightなどのマップと、Material Makerで開いて編集できる.ptexを出力します。READMEには12カテゴリ・55件の編集可能な作例があると記載されています。

## 目的・背景

- 既存のMaterial Makerチェックアウトを使い、コーディングエージェントがプロシージャル素材の初稿を作るためのMCPサーバーです。READMEは、出力をアプリ内で仕上げる前提の実験的プロジェクトと説明しています。

## 依存関係

- Python 3.10以上、Godot 4.7.x、Material Makerプロジェクトのチェックアウトが必要です。Material Makerのノード定義を読み込み、Godotのヘッドレスエクスポートを利用します。Material Maker側にはチェックアウト直下のsteam_appid.txt（4110830）が必要とREADMEに記載されています。

## 実行条件

- READMEではWindowsを唯一の完全検証済み環境としています。macOS/Linuxでは通常のGodotバイナリへフォールバックしますが、その経路は未テストです。Pythonは3.13で開発・検証され、3.10以上が要件として記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載された対応手順は、リポジトリをcloneし、仮想環境を作成して有効化することです。実行には別途Material Makerのチェックアウトを用意し、ルートに4110830を記載したsteam_appid.txtを作成します。READMEの提示部分にはMCPクライアントへの接続設定手順は含まれていません。

## 変更履歴

- 2026-12-24: 初回登録
