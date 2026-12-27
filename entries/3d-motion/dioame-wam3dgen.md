---
name: "wam3dgen"
genre: "3d-motion"
url: "https://github.com/dioame/wam3dgen"
repo: "dioame/wam3dgen"
license: "MIT"
stars: 18
language: "Python"
created: "2026-12-01"
updated: "2026-12-14"
forks: 2
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 1677
archived: false
flags: ["unverified"]
risk_notes: "READMEは4 GB GPUでの動作や約2分の生成を述べているが、ここでは独立検証していない。READMEではTripoSRの重み（約1.7 GB）を初回取得し、初回リグでMediaPipeを取得すると説明しているため、完全オフラインで導入・初回実行できるとは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131305491372589295"]
fetched_at: "2026-12-27T18:48:39.695191+00:00"
---

# wam3dgen

## 出来ること

- 単一の2D画像からUnity向けの3Dメッシュを生成し、20,000面に削減、2048 pxのアルベドとベイク済み法線マップを出力するとREADMEは説明する。FBXとGLBに対応。キャラクターには自動関節検出とスキンウェイトを適用し、Run / Sprint / Walk / Idle / Attackのアニメーションを付ける。小道具・乗り物・バストは静的メッシュとして扱う。これらはREADMEに記載された機能で、独立した実機検証はしていない。

## 目的・背景

- READMEでは、画像からローカル環境でUnity向け素材を作るために開発したと説明している。生成にはTripoSRを使用し、README記載のライセンスはMIT。

## 依存関係

- READMEに記載された主な要件はPython 3.11、uv、Blender 5.3、NVIDIA GPU（最低4 GB VRAMの構成例はRTX 3050 Laptop）、RAM 8 GB、約6 GBのディスク容量。CPUでも動作するが非常に遅いと記載。Unity 6はプレイグラウンドと自動Unityテスト用の任意要件。初回生成時にTripoSRの重み約1.7 GBを取得し、初回リグ時にMediaPipeを取得する。

## 実行条件

- READMEの対応OS欄はWindows 10/11を最小環境として示し、Pythonコードはクロスプラットフォームと説明。CUDA 12.1版PyTorchを使用し、CPU実行も可能だが非常に遅い。Blender 5.3が必要。READMEには4 GB VRAMのRTX 3050 Laptopで構築したとあるが、独立検証はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: リポジトリをcloneして`cd wam3dgen`、`uv sync --python 3.11`を実行し、Blender 5.3をインストールする。画像を`input/`に置き、`uv run wam3dgen input\ranger.png --height 1.8 --preview`で生成。キャラクターは`uv run wam3dgen-rig ranger`でリグとアニメーションを作成し、`uv run wam3dgen-sync ranger`でUnityプレイグラウンドへコピーする。

## 変更履歴

- 2026-12-27: 初回登録
