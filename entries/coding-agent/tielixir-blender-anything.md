---
name: "BLENDER-ANYTHING"
genre: "coding-agent"
url: "https://github.com/TiElixir/blender-anything"
repo: "TiElixir/blender-anything"
license: "MIT"
stars: 286
language: "Python"
created: "2026-12-16"
updated: "2026-12-16"
forks: 20
open_issues: 1
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 20053
archived: false
flags: ["unverified"]
risk_notes: "精度の数値はREADME記載の合成テスト映像での結果で、実映像での再現性は確認できていません。Claude Code以外のエージェントは未試行とREADMEに記載されています。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/yttySs/status/2133353558309507459"]
fetched_at: "2026-12-17T02:56:33.121248+00:00"
---

# BLENDER-ANYTHING

## 出来ること

- READMEでは、実際の場所を撮影した動画からカメラ位置、壁・床・物体を推定し、実寸スケールのBlenderシーンを作成すると説明されています。測定・推定・推測した対象を区別し、誤差がある場合はセンチメートルで示すとの説明もあります。これらはREADMEに記載された機能説明です。

## 目的・背景

- 実空間の動画をもとにBlenderで編集可能な3Dシーンを再構築し、カメラ移動や照明を映像に合わせることを目的とするツールです。既知の寸法、ロボット掃除機の間取り図、3Dスキャンを入力または照合に利用できます。

## 依存関係

- README記載の必要ソフトウェアはBlender 5、ffmpeg、Python 3.10以降です。Pythonパッケージとして numpy、scipy、pillow のインストール手順が記載されています。

## 実行条件

- Claude Codeでは、`/plugin marketplace add TiElixir/blender-anything`、続けて`/plugin install blender-anything@blender-anything`を実行し、`pip install numpy scipy pillow`でPythonパッケージを導入する手順です。その後、入力動画のパスや既知寸法を指定して再構築を依頼します。READMEによれば、他のSKILL.md対応エージェントでもスキルフォルダーを利用できますが、試行済みなのはClaude CodeとClaude Opus 5.5のみです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Blender 5、ffmpeg、Python 3.10以降を用意します。2. Claude Codeで`/plugin marketplace add TiElixir/blender-anything`と`/plugin install blender-anything@blender-anything`を実行します。3. `pip install numpy scipy pillow`を実行します。4. 動画の場所と、分かる場合は床タイルなどの既知寸法を指定して、動画からの再構築を依頼します。撮影時はゆっくり移動し、場面を重ねて撮影し、床と既知寸法の対象を映すことがREADMEで推奨されています。

## 変更履歴

- 2026-12-17: 初回登録
