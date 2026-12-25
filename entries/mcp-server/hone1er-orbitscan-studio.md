---
name: "OrbitScan Studio"
genre: "mcp-server"
url: "https://github.com/hone1er/orbitscan-studio"
repo: "hone1er/orbitscan-studio"
license: "AGPL-3.0"
stars: 48
language: "Python"
created: "2026-12-14"
updated: "2026-12-25"
forks: 5
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 51260
archived: false
flags: ["unverified"]
risk_notes: "自動化モーター付きリグと電子機器はREADMEで物理組立・実機テスト未了と明記。精度±0.1–0.3 mmは合成ベンチマーク上の目標値で、実環境での精度を示すものではない。添付READMEが途中で切れているため、依存関係・OS別の実行条件・最短手順の続きは確認できない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2136316068058861588"]
fetched_at: "2026-12-25T11:35:14.124877+00:00"
---

# OrbitScan Studio

## 出来ること

- 公式READMEは、単一iPhoneを使うハンドヘルド（マットなし）またはArUco校正マットによるフォトグラメトリ、手動・モーター式ターンテーブルの印刷キット、CAD非依存のMesh-to-CAD機能を掲げる。`bin/orbitscan-mcp`には、メッシュ検査、断面取得、プリミティブ特徴検出、CADとスキャンの比較、印刷適性QA、比較ビュー描画の6つの決定的なメッシュ解析・QAツールがあると記載。これらの性能・効果はREADMEの説明であり、独立実測は確認していない。

## 目的・背景

- READMEは、iPhoneをローカル中心の3Dスキャンおよびリバースエンジニアリング環境として使い、手動ターンテーブルや後付け可能なモーター式リグを活用する構成を説明している。クラウド依存を避ける設計を掲げる。

## 依存関係

- 添付されたREADMEの表示範囲では依存関係を確認できない。

## 実行条件

- README冒頭のバッジにはPython 3.11+とある。macOS Apple Siliconでは初回起動時にRealityKit GPUエンジンをコンパイルすると記載されているが、READMEがこの直後で途切れているため、他OSを含む条件の全容は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startにある表示範囲では、リポジトリをcloneしてディレクトリへ移動し、Python仮想環境を作成・有効化、`requirements.txt`から依存をインストールし、`.env.example`を`.env`へコピーする手順が示されている。残りの手順は添付READMEで確認できない。

## 変更履歴

- 2026-12-25: 初回登録
