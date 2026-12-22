---
name: "Pyrite64"
genre: "other"
url: "https://github.com/HailToDodongo/pyrite64"
flags: ["unverified"]
risk_notes: "READMEによると開発初期で機能やドキュメントが未完成、APIの破壊的変更が予想される。実用性と再現性は未確認。"
repo: "HailToDodongo/pyrite64"
stars: 3320
forks: 153
open_issues: 18
size_kb: 13553
language: "C++"
created: "2025-09-23"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 10
commits_90d: 66
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122608178302972197"]
fetched_at: "2026-12-22T17:15:42.661037+00:00"
---

# Pyrite64

## 出来ること

- 実機N64または精度の高いエミュレーターで動作する3Dゲーム向けのビジュアルエディターとランタイム。GLTFモデルをインポートでき、Blenderのfast64マテリアルに対応。HDRとBloom、大きなテクスチャの描画、シーン管理、描画、衝突判定、音声、アセットの自動メモリ解放、基本的な制御フローを組むノードグラフをREADMEが案内している。

## 目的・背景

- 実機N64で動作するゲーム制作を主眼とする。READMEは、独自のプロプライエタリなN64 SDKやライブラリを使用しないと説明している。

## 依存関係

- READMEはRDKとtiny3dを使用すると記載。エディター内の外部ライブラリのライセンスはvendored配下の各ディレクトリを参照するよう案内している。

## 実行条件

- PCでゲームを実行・テストするには精度の高いエミュレーターが必要。READMEはAres v147以降とgopher64を例示している。Windowsではツールチェーンを自動インストールする機能がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開始前にFAQを読み、一般ドキュメントのビルド案内に従ってエディターを構築する。READMEには詳細なゲーム制作手順は含まれていない。

## 変更履歴

- 2026-12-22: 初回登録
