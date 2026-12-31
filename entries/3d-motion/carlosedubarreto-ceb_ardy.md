---
name: "CEB Ardy"
genre: "3d-motion"
url: "https://github.com/carlosedubarreto/CEB_Ardy"
repo: "carlosedubarreto/CEB_Ardy"
license: "unknown"
stars: 14
language: "Python"
created: "2026-09-24"
updated: "2026-09-24"
forks: 4
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1553
archived: false
flags: ["unverified"]
risk_notes: "READMEはARDYランタイム、ARDYリポジトリとモデルチェックポイントが必要とするが、その取得元・ライセンス・実用条件は提示部分で確認できない。README内の動作・品質に関する説明は作者による記述で、独立検証ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138281460737995166"]
fetched_at: "2026-12-30T23:52:09.706728+00:00"
---

# CEB Ardy

## 出来ること

- Blender上でARDYモーション生成を操作するアドオン。READMEにはライブのテキスト指示、フレームごとのプロンプト予約、3D空間のwaypoint、指定フレームのポーズ制約とIKコントロールリグ、生成モーションのNLA strip保存、アクション管理、群衆配置・シミュレーション機能が記載されている。これらはREADME上の説明で、独立した動作確認ではない。

## 目的・背景

- NVIDIA ARDYのモーション生成をBlenderの3D Viewportへ統合し、キャラクターのモーション生成・誘導・レイヤー化を行うためのアドオンとして作者が説明している。

## 依存関係

- READMEによると、ARDYランタイム環境としてPython 3.11、CUDA対応PyTorch、ARDYリポジトリとモデルチェックポイント、およびnumpy、torch、einops、viser等が必要。

## 実行条件

- README記載の条件はBlender 4.4.0以降（4.4、4.5でテストしたとの記載）、Windows 10/11 64-bit、CUDA対応NVIDIA GPU。Python 3.11のポータブル環境または仮想環境も必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: アドオンをBlenderのPreferences > Add-onsからインストールし、CEB Ardyの設定でPython/ARDY環境のフォルダを指定する。3D ViewportのNパネルにあるCEBタブからStart Serverを押し、キャラクターを追加してConnect Streamを選ぶ。Live Promptに指示を入力する。フレーム予約はPrompt Scheduleで項目とフレームを追加し、Waypointアイコンで作成したEmptyを移動して目的地を設定する。

## 変更履歴

- 2026-12-31: 初回登録
