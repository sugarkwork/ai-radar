---
name: "Ouranix"
genre: "agent-framework"
url: "https://github.com/ChthollySeniorious1105/ouranix"
flags: ["unverified"]
risk_notes: "READMEの機能説明とベンチマーク記述は作者によるもの。独立した実機検証は未確認。"
repo: "ChthollySeniorious1105/ouranix"
stars: 14
forks: 6
open_issues: 0
size_kb: 53523
language: "Rust"
created: "2026-12-03"
updated: "2026-12-16"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132120861171728664"]
fetched_at: "2026-12-26T23:46:30.436391+00:00"
---

# Ouranix

## 出来ること

- Minecraft Java向けのローカルRustボクセルエンジン。READMEは、決定論的なボクセルコンパイル、Rhaiによるプログラム可能な形状、物理監査と自動修復、`.litematic`／`.schem`の検証、MCPサーバー、Three.js WebGL2の3D Studioを説明している。`wgpu`はオフラインのレイキャスト、ミニマップ、地形、侵食用の任意機能として記載されている。これらはREADME上の説明で、独立検証済みの効果ではない。

## 目的・背景

- READMEは、3D拡散モデルによるMinecraft構造物生成ではブロック状態の誤りが階段の向きや屋根、歩行可能な内部に影響すると説明し、計画と決定論的コンパイル、独立検証を分ける設計の背景としている。この評価と過去モデルの数値は作者の記述。

## 依存関係

- 配布アーカイブの利用にはNode.jsやPythonは不要とREADMEに記載。ソースからのビルドにはRust 1.89以上（Edition 2024）が必要。MCP接続時に外部AIモデルやエージェントを利用する場合のAPI料金・トークン消費は利用者負担と記載されている。

## 実行条件

- README記載の配布対象はWindows x64、Linux x64、macOS Universal。アーカイブを展開して実行し、`./ouranix connect`でMCPクライアントを接続する手順がある。起動時はHTTP `:7860`とPure-TCP `:7861`を使い、Studioをブラウザーで開く。GPU機能は`--no-gpu`で無効化できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ReleasesのLatestから対象OSのアーカイブを入手して展開する。2. `ouranix`を起動する。3. `./ouranix connect`を実行してMCPクライアントを接続する。検証ビルドも行う場合は`./ouranix connect --smoke`。ソースビルドではREADME記載のRust要件を満たしたうえで`cargo build --release --locked --bin ouranix`を実行する。

## 変更履歴

- 2026-12-26: 初回登録
