---
name: "Proscenium for Blender"
genre: "3d-motion"
url: "https://github.com/vkfolio/proscenium-blender"
repo: "vkfolio/proscenium-blender"
license: "GPL-3.0"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHub測定値のライセンスGPL-3.0とREADMEのGPL-3.0-or-later表記が異なる。適用条件は提供資料だけでは確定できない。 投稿にあるNVIDIA Kimodo対応はREADMEで確認できず、対象モデルは不明。READMEはBlender 5.0以上と無料Animaticaアカウントを必要条件としている。GitHubのライセンス情報はGPL-3.0だが、READMEはGPL-3.0-or-laterと記載しており、適用条件はLICENSEとの照合が必要。動作・実用性は独立確認していない。"
stars: 0
forks: 0
open_issues: 0
size_kb: 725
language: "unknown"
created: "2026-07-24"
updated: "2026-05-31"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2137609531890753932"]
fetched_at: "2026-12-29T03:50:05.020003+00:00"
---

# Proscenium for Blender

## 出来ること

- READMEによると、テキストプロンプトやキーポーズからフレーム範囲のモーションを生成し、現在フレームの単一ポーズも生成できる。タイムライン上のプロンプトブロック、キャラクターの経路、手足の固定を指定でき、生成結果をプレビューして採用または却下できる。

## 目的・背景

- Blender内でキャラクターのモーションを生成・調整するアドオンとして案内されている。投稿はNVIDIA Kimodoを使うと説明しているが、提供されたREADMEではモデル名を確認できない。

## 依存関係

- READMEでは、クラウド利用時にAnimaticaアカウントが必要とされている。既定の生成先はAnimatica Cloudで、ローカルGPUは不要と記載。自前サーバーでの実行方法も案内されているが、詳細な依存関係は提供されたREADME本文では不明。

## 実行条件

- README記載の要件はBlender 5.0以上と無料のAnimaticaアカウント。アドオン設定でサインインし、3D ViewのNパネルにあるProsceniumタブから接続してモデルを選び、対象アーマチュアを指定して生成する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内: GitHub ReleasesからアドオンZIPを取得し、Blenderの Edit → Preferences → Add-ons → Install… でインストールして有効化する。Proscenium設定でAnimaticaにサインインし、3D ViewのNパネルから接続、モデルと対象アーマチュアを選択する。プロンプトや制約を追加してGenerate Motionを実行し、結果をAcceptまたはRejectする。

## 変更履歴

- 2026-12-29: 初回登録
