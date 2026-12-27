---
name: "aimocap：视频から双人動作を解算し、MetaHuman向けシーケンスを生成するUE5ツール"
genre: "3d-motion"
url: "https://github.com/darcyjia/ue5-ai-mocap"
repo: "darcyjia/ue5-ai-mocap"
license: "MIT"
stars: 22
language: "Python"
created: "2026-10-15"
updated: "2026-10-25"
forks: 4
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 46
size_kb: 358
archived: false
flags: ["unverified"]
risk_notes: "作者による動作確認環境はWindows 11、RTX 3090、UE 5.8のみ。READMEは作者自身のPCでのテストと記載しており、独立した動作検証はない（unverified）。READMEではSMPL/SMPL-Xを非商用研究ライセンス・個人利用のみとしている。第三者依存物の個別条件は各ライセンスの確認が必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131667875345657888"]
fetched_at: "2026-12-27T10:58:39.109290+00:00"
---

# aimocap：视频から双人動作を解算し、MetaHuman向けシーケンスを生成するUE5ツール

## 出来ること

- 既存動画、またはSeedanceで生成した動画から複数人の動作を解算し、共有座標系への整列、重力・足元補正を行う。手型や受撃反応は時間範囲・時刻を指定して編集でき、BlenderでFBXを書き出してMetaHumanへリターゲットし、専用レベルとLevel Sequenceを作成する。README記載の段階構成はgenerate、solve、clean、hands、impact、face、preview、fbx、ue、qc。

## 目的・背景

- 動画から双人動作をMetaHuman用に変換するワークフローを提供する。READMEにはGVHMRによる人物ごとの動作解算、足の接地検出とIK、手型・受撃反応の編集、UEでのリターゲットと質検レポート作成が説明されている。

## 依存関係

- README記載: Unreal Engine 5.8、Blender 4.5、GVHMR（WSL2）、Windows上のPython、手型認識用MediaPipe、Seedance生成を使う場合は即梦CLI。GVHMR、SMPL-X等の第三者コンポーネントには各自のライセンスが適用される。

## 実行条件

- 作者の記載ではWindows 11、RTX 3090、UE 5.8でテスト。新規環境ではdocs/INSTALL.mdを参照し、依存関係を入れた後に `python -m aimocap setup --project <工程.uproject> --write --install-plugin` と `python -m aimocap doctor` を実行する。UE段階のコマンドライン実行前はUEエディターを閉じる必要がある。READMEは作者自身のPCでのみテストしたと明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既存動画は `python -m aimocap new fight_01 --video <動画.mp4>` の後に `python -m aimocap run fight_01`。生成動画を使う場合は `aimocap plate` で構図板を作成し、選んだ画像と編排プロンプトを `aimocap new` に渡す。生成処理は积分を消費し、実行時に `--allow-spend` が必要。処理状況は `python -m aimocap status fight_01` で確認できる。

## 変更履歴

- 2026-12-27: 初回登録
