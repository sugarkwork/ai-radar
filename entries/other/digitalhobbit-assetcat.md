---
name: "AssetCat"
genre: "other"
url: "https://github.com/digitalhobbit/assetcat"
flags: ["unverified"]
risk_notes: "READMEによると特定の素材ライブラリを中心に設計されており、他の構成ではフォルダー分類の修正が必要になる場合がある。"
repo: "digitalhobbit/assetcat"
stars: 78
forks: 7
open_issues: 0
size_kb: 3344
language: "Python"
created: "2026-11-08"
updated: "2026-12-13"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123363155481108914"]
fetched_at: "2026-12-25T01:10:42.374752+00:00"
---

# AssetCat

## 出来ること

- 素材名・フォルダー名・ファイル名・READMEを検索し、画像を自然言語で探せる。3Dモデルの表示やアニメーションクリップの再生、リグの有無による絞り込みにも対応すると説明されている。ライセンスやAI生成の有無をパック単位で管理し、素材とクレジットをプロジェクトへコピーできる。

## 目的・背景

- 大量のゲーム素材から用途に合うものを探し、ライセンス情報を引き継ぐためのローカルWeb UI・CLI。メモやタグなどは素材ライブラリに隣接するTOMLファイルに保存される。

## 依存関係

- Python 3.12以上。uv、pipx、pipによる導入方法が記載されている。自然言語検索や自動タグ付けには任意のローカルAI機能を使用する。モデル名や追加依存パッケージは提供READMEの範囲では不明。

## 実行条件

- READMEではmacOS、Windows、Linuxを対象としている。素材ライブラリのパスを指定して初期化し、インデックスを作成する。ライブラリ内ではAssetCat自身のプロファルダーに書き込むと説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. uv tool install assetcat で導入する。
2. assetcat init ~/Assets で素材フォルダーを指定する。
3. assetcat index で索引を作成する。
4. assetcat serve --open でブラウザーを開く。
5. Layoutで分類を確認し、Edit curationでライセンス情報を登録する。
6. assetcat doctor で残っている設定項目を確認する。

## 変更履歴

- 2026-12-25: 初回登録
