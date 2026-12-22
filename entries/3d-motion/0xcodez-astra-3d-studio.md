---
name: "Astra 3D Studio"
genre: "3d-motion"
url: "https://github.com/0xCodez/astra-3d-studio"
flags: ["unverified"]
risk_notes: "リポジトリ自体のライセンスは確認できない。BlenderとUnreal Engineの具体的な対応バージョンは添付READMEに記載がない。 GitHub APIでライセンスを確認できていません。"
repo: "0xCodez/astra-3d-studio"
stars: 199
forks: 19
open_issues: 0
size_kb: 15907
language: "JavaScript"
created: "2026-12-18"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134835496371073530"]
fetched_at: "2026-12-21T13:09:43.860731+00:00"
---

# Astra 3D Studio

## 出来ること

- READMEによると、Three.js、Blender、Unreal Engine 5を使った3D制作例を収録する。光、素材、物理と音、布の動き、シーン構成の5研究例があり、完成・クレイ・ワイヤーフレームの各表示を比較できる。CLIは依頼文とレビュー用チェックリストを含むシーンのひな形を生成する。

## 目的・背景

- 3Dシーンの制作と確認をコード中心で進めるためのワークショップ。READMEでは生成画像や外部から取得した素材を使わず、形状、材質、光、動き、音をコードで構築すると説明している。CLIは言語モデルを実行せず、利用者が必要に応じてコーディングエージェントへ依頼文を渡す。

## 依存関係

- Node.jsとnpmを基本とする。対話型研究例にはThree.js、フレーム確認にはPlaywrightを使用する。Blender用のbpyスクリプトとUnreal Engine 5用のPythonブリッジは別途実行する。物理と音の研究例ではWeb Audioを使用する。

## 実行条件

- READMEの指定はNode.js 22.12以上または24以上。BlenderとUnreal Engineは個別に実行する。Three.jsのシーンでは時刻と表示パスをURLパラメータで指定できるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリで `npm ci`、`npm run doctor`、`npm run dev` を順に実行し、表示されたローカルURLを開く。新規シーンは `npm run brief -- "A brass tide dial with a blue enamel face and a turning moon" --slug tide-dial` でひな形を作る。生成されたBRIEF.mdをエージェントに渡すか、自分で制作する。`npm run dev` で `/work/tide-dial/` を開き、`npm run render -- work/tide-dial --out ../tide-dial-proof` でレンダリングを指示する。

## 変更履歴

- 2026-12-22: 初回登録
