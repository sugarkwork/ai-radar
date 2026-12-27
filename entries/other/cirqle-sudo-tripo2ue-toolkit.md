---
name: "Tripo to UE Toolkit"
genre: "other"
url: "https://github.com/Cirqle-sudo/tripo2ue-toolkit"
repo: "Cirqle-sudo/tripo2ue-toolkit"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-07"
updated: "2026-12-07"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 383
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能とベンチマークは作者による説明で、独立した動作確認や再現性は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/xueyu1125/status/2131732407040823400"]
fetched_at: "2026-12-27T11:17:36.796699+00:00"
---

# Tripo to UE Toolkit

## 出来ること

- Blender上で3DアセットをUnreal Engine 5向けに整えるアドオン。READMEでは、命名・回転・スケール・原点の正規化、元メッシュを保持したローポリ生成、Smart UV展開、CyclesによるNormal・BaseColor・Metallic・Roughnessマップのベイク、UCX衝突形状生成、FBXとPNGテクスチャの出力を説明している。

## 目的・背景

- READMEによると、AI生成メッシュなどに見られる高密度ポリゴン、不統一なスケール、中心からずれたピボット、分断されたUV、衝突形状の欠如を含むアセットを、UE5向けに整える目的のツール。

## 依存関係

- READMEに明記された実行環境はBlender 5.2以降。PBRベイクにはCyclesを使用する。Unreal Engine 5向けのFBX出力を想定している。追加の外部依存関係はREADMEに記載なし。

## 実行条件

- READMEの手順では、リリースページから`tripo2ue_toolkit.py`を取得し、BlenderのPreferences → Add-ons → Install from Diskでインストールして有効化する。3D Viewportで`N`を押し、`Tripo2UE`タブを開く。Blender 5.2以降が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リリースページから`tripo2ue_toolkit.py`を取得する。2. Blender 5.2以降のPreferences → Add-onsでInstall from Diskを選び、ファイルを指定してアドオンを有効化する。3. 3D Viewportで`N`を押して`Tripo2UE`タブを開く。4. README記載の工程から必要なものを実行し、FBXとテクスチャを出力する。

## 変更履歴

- 2026-12-27: 初回登録
