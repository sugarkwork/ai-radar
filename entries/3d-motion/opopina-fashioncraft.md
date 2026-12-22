---
name: "FashionCraft"
genre: "3d-motion"
url: "https://github.com/opopina/fashioncraft"
flags: ["unverified"]
risk_notes: "開発初期のアルファ版。READMEによると、密な衣服ではシミュレーションが遅い、安定しない、失敗する場合がある。"
repo: "opopina/fashioncraft"
stars: 155
forks: 23
open_issues: 44
size_kb: 72781
language: "Rust"
created: "2026-11-21"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134801270938714516"]
fetched_at: "2026-12-21T08:28:51.115904+00:00"
---

# FashionCraft

## 出来ること

- 2Dで型紙を描き、縫合してアバターに着せ、GPUで布のドレープを表示する。DXF-AAMA・DXF-ASTMの入出力、型紙のグレーディング、1:1 PDF印刷、プリーツ、OBJ・glTF/GLB・FBX・Alembic・USD/USDZなどへの書き出しをREADMEが紹介している。

## 目的・背景

- 衣服の型紙設計と3D着装の確認を同じ画面で進め、既存のパターンCADや3D制作工程と連携するためのMITライセンスのツール。

## 依存関係

- Rust、wgpu、eguiを使用するとREADMEに記載。内蔵アシスタントの利用には対応する外部AIのログイン、APIキー、またはローカルモデルを使う方式が紹介されている。

## 実行条件

- READMEの0.2.9配布案内ではWindows 10/11 64-bit、macOS 11以降のApple silicon・Intel、Linux x86-64。GPUの具体的な最低要件は添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsではMSIを実行するか、portable ZIPを展開してfashioncraft.exeを開く。型紙を2Dボードで描き、縫合してアバターに着せ、3Dビューで布を確認する。

## 変更履歴

- 2026-12-22: 初回登録
