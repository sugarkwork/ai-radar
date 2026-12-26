---
name: "UPKGBlend"
genre: "other"
url: "https://github.com/nightmar3-xyu/UPKGBlend"
flags: ["unverified"]
risk_notes: "機能説明はリポジトリREADMEの記述に基づき、実機での動作は独立に確認していません。Prefab・シーン再構築はbest-effortで、すべてのUnityコンポーネントや機能を再現するものではありません。アニメーション変換は実験的で、ボーンアニメーション再構築には対応しないとREADMEに記載されています。"
repo: "nightmar3-xyu/UPKGBlend"
stars: 4
forks: 0
open_issues: 0
size_kb: 279
language: "Python"
created: "2026-10-24"
updated: "2026-12-05"
archived: false
license: "GPL-3.0"
commits_30d: 11
commits_90d: 15
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/nagi_aiwatch/status/2132322293326258274"]
fetched_at: "2026-12-26T20:20:54.807291+00:00"
---

# UPKGBlend

## 出来ること

- READMEによると、.unitypackage内の対応モデル形式（FBX、OBJ、DAE、glTF、GLB）、テクスチャ、UnityマテリアルをBlenderへ取り込みます。マテリアル変換、Prefab階層やシーンの再構築、Unityアニメーションクリップの変換にも対応すると説明されています。音声などBlenderへ直接取り込まない素材は外部ディレクトリへ抽出します。

## 目的・背景

- Unityプロジェクトの素材をBlenderへ移す際の抽出、取り込み、変換を簡略化することを目的とするアドオンです。

## 依存関係

- READMEにはPythonライブラリなどの追加依存関係の記載はありません。.unitypackage内に対応する素材データが必要です。

## 実行条件

- README記載の要件はBlender 4.2.0以降と、対応素材を含むUnity .unitypackageです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEでは、.unitypackageまたは.matファイルのドラッグ＆ドロップに対応すると説明されています。素材選択画面から個別のモデル、Prefab、シーン、マテリアル、テクスチャを選択して取り込めます。具体的な導入手順は提示されたREADME本文に記載されていません。

## 変更履歴

- 2026-12-26: 初回登録
