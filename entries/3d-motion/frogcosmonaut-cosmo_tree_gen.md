---
name: "Cosmo Tree Gen"
genre: "3d-motion"
url: "https://github.com/FrogCosmonaut/cosmo_tree_gen"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はCosmo Tree Gen 1.1と記載するが、添付READMEには製品バージョン1.1の記載がない。明示的な矛盾は確認できない。"
repo: "FrogCosmonaut/cosmo_tree_gen"
stars: 249
forks: 28
open_issues: 1
size_kb: 32596
language: "GDScript"
created: "2026-10-27"
updated: "2026-11-22"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123514147015213386"]
fetched_at: "2026-12-25T05:11:25.903267+00:00"
---

# Cosmo Tree Gen

## 出来ること

- Godotエディタ内で幹・枝・葉を調整し、シード変更やプリセット保存ができる。READMEによると、距離と簡略化率を設定したLOD、衝突形状、遠景用のビルボードを生成し、glb/glTFに書き出せる。スクリプトからの一括生成用APIも公開されている。

## 目的・背景

- ゲーム内の樹木を編集し、近景から遠景までの表示に使うメッシュを生成するためのアドオン。作者は枝の簡略化時に葉の形状を保つため、葉カードを少数の大きなカードに置き換える方式を説明している。

## 依存関係

- Godot 4.6以上が必要。追加の外部依存関係はREADMEに記載されていない。

## 実行条件

- Godot 4.6以上。作者の開発環境は4.6.2.stable。リポジトリはMITライセンス。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. addons/cosmo_tree_gen/ をGodotプロジェクトにコピーする。
2. アドオンを有効化する。
3. CosmoTreeGen ノードを追加する。
4. ツールバーでプリセットを選択する。

## 変更履歴

- 2026-12-25: 初回登録
