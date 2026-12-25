---
name: "Voxel Bouquet"
genre: "3d-motion"
url: "https://github.com/ghxfo/voxel-bouquet"
flags: ["unverified"]
risk_notes: "素材・コードのライセンス条件は提供READMEから確認できない。requirements.txtの具体的な依存パッケージと必要なPythonバージョンも不明。 GitHub APIでライセンスを確認できていません。"
repo: "ghxfo/voxel-bouquet"
stars: 31
forks: 24
open_issues: 8
size_kb: 5095
language: "Python"
created: "2026-11-26"
updated: "2026-12-01"
archived: false
license: "unknown"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133547774746689748"]
fetched_at: "2026-12-25T03:10:11.666798+00:00"
---

# Voxel Bouquet

## 出来ること

- バラ、花、チューリップ、デイジー、ラベンダーを組み合わせ、色、サイズ、包装、リボンを変更できる。8種類のプリセット、360度回転、ズーム、最大40文字の立体ピクセル文字タグを備えるとREADMEは説明する。ブラウザー版とデスクトップ版の起動方法が記載されている。

## 目的・背景

- 約70万セルの3Dボクセル格子に幾何学的な規則でブロックを配置する。花の配置には球面座標と回転行列、バラの花弁には極座標・放物線・剰余演算、包装には円錐と正弦波を使う。可視面の抽出、アンビエントオクルージョン、GPUによるプラスチック風描画を組み合わせると説明されている。

## 依存関係

- デスクトップ版はPythonとrequirements.txtに指定された依存関係を使用する。個別パッケージ名は提供READMEに記載されていない。ブラウザー版はインストール不要とされる。

## 実行条件

- READMEはWindowsとmacOSの起動スクリプトを案内する。ブラウザー版はPC、スマートフォン、タブレット対応と記載。GPU描画を使用し、古いPC向けにSHADOW_MAP_SIZEとMSAA_SAMPLESを下げる設定が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- [ブラウザー版](https://ghxfo.github.io/voxel-bouquet/)を開き、Designで花束を編集し、Writeでメッセージを入力する。デスクトップ版はPythonを導入してリポジトリを展開し、Windowsではrun_windows.bat、macOSではrun_mac.commandを開く。端末では `pip install -r requirements.txt` の後に `python voxel_bouquet.py` を実行する。

## 変更履歴

- 2026-12-25: 初回登録
