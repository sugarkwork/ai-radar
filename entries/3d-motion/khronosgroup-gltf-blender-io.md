---
name: "KhronosGroup/glTF-Blender-IO"
genre: "3d-motion"
url: "https://github.com/KhronosGroup/glTF-Blender-IO"
repo: "KhronosGroup/glTF-Blender-IO"
stars: 1720
forks: 387
open_issues: 270
size_kb: 56250
language: "Python"
created: "2018-07-13"
updated: "2026-12-19"
archived: false
license: "Apache-2.0"
commits_30d: 44
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/0xKense1/status/2134300535754805653"]
fetched_at: "2026-12-20T07:29:57.236387+00:00"
---

# KhronosGroup/glTF-Blender-IO

## 出来ること

- 公式READMEによると、Blender用のglTF 2.0インポーターとエクスポーターを提供する。インポートとエクスポートで共通のPythonコードを使い、往復処理にも対応する。

## 目的・背景

- READMEでは、glTF 2.0形式のBlender入出力を扱うプロジェクトと説明されている。機能追加や修正の継続的な品質確認のため、コミットやプルリクエスト後にエクスポート結果の検証と、インポート・エクスポート往復後の検証結果比較を行うCIがある。

## 依存関係

- READMEに記載された通常利用時の追加依存関係は確認できない。ローカルテストには、対象バージョンのBlender実行ファイルと最新のYarnが必要とされている。

## 実行条件

- READMEによると、Blender 2.80以降ではアドオンがBlender本体に同梱され、既定で有効。Blender 2.79向けの最終版は別のリリースとして案内されている。README記載時点の安定版はBlender 5.0、LTS版は4.5.x。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Blender 2.80以降では同梱アドオンを利用する。再インストールする場合や開発中の変更を試す場合は、READMEの手順に従い `addons/io_scene_gltf2` フォルダーをBlenderインストール先の `scripts/addons_core/` にコピーし、Add-onsタブで有効化する。

## 変更履歴

- 2026-12-20: 初回登録
