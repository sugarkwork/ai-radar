---
name: "SnapHead"
genre: "3d-motion"
url: "https://github.com/SnapHead3D/SnapHead"
repo: "SnapHead3D/SnapHead"
license: "Apache-2.0"
stars: 24
language: "Python"
created: "2026-12-24"
updated: "2026-12-27"
forks: 2
open_issues: 1
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 12447
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は編集用スライダーを28個と説明するが、公式READMEは31個と記載している。本文ではREADMEの31個を採用。 READMEでは、コードはApache-2.0、付属形状パラメータはCC BY-NC 4.0、ダウンロードモデルは個別条件とされている。素材ごとの利用条件は各配布物の規約確認が必要。READMEはLinux対応を示す。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2137081042469040622"]
fetched_at: "2026-12-27T13:33:17.820460+00:00"
---

# SnapHead

## 出来ること

- 写真からテクスチャ付きの3D頭部を生成し、GLBでBlenderに取り込める。複数写真を使うと、顎・首・横顔の再現に反映されるとREADMEは説明している。顔・頭皮・首のbase color、normal、roughnessマップを含むGLBを出力でき、OBJ、FBX、USDZにも出力可能。顔の形状調整用に31個のスライダーがある。

## 目的・背景

- コーディングエージェントに写真と指示を渡し、3D頭部の生成、プレビュー確認、編集、書き出しを行うためのツールとして案内されている。

## 依存関係

- 初回セットアップ時にモデルと依存関係を約3.92 GiBダウンロードする。READMEは詳細な依存パッケージ一覧を示していない。

## 実行条件

- READMEが案内する配布パッケージと実行手順はLinux向け。再構成処理はローカルCPUで動作し、GPU不要。インストール後はオフライン動作に対応するとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linuxパッケージをダウンロードして展開し、展開先で `./install.sh` を実行後、`~/.local/bin/snaphead build "portrait.jpg" --wait` を実行する。初回セットアップではモデルと依存関係のダウンロードが発生する。

## 変更履歴

- 2026-12-27: 初回登録
