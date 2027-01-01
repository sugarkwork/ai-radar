---
name: "Image2Mecha"
genre: "3d-motion"
url: "https://github.com/koiusa/Image2Mecha"
repo: "koiusa/Image2Mecha"
license: "MIT"
stars: 38
language: "Python"
created: "2026-12-28"
updated: "2026-12-29"
forks: 2
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 1648
archived: false
flags: ["unverified"]
risk_notes: "作者の説明ではモデリングにOpus 5.6、画像補完にCodex、画像解析にOpenCVを使用しますが、各工程の品質や再現性は独立確認していません。動作確認環境はWindows 11、Blender 5.3.1、Unreal Engine 5.8.4です。新規制作にはレイトレーシング対応GPU、Python 3.12または3.13とrequirements.txt記載ライブラリ、FFmpeg、Git、Git LFSが必要です。四面図の自動生成はCodexログインまたはOPENAI_API_KEYが必要で、API利用は有料とREADMEに記載されています。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2137745168644075894"]
fetched_at: "2027-01-01T04:58:24.907453+00:00"
---

# Image2Mecha

## 出来ること

- 1枚の原画から、関節で動くメカの3DモデルとアニメーションをBlenderで制作するツールです。READMEでは、モデリングにOpus 5.6、画像補完にCodex、画像解析にOpenCVを使用すると説明されています。作者が公開する6機の作例には、原画、部品コード、完成動画、Blenderファイルが含まれます。

## 目的・背景

- 原画をもとに関節可動メカを作り、Blenderでアニメーションや動画出力を行う制作フローを提供します。Unreal Engineはリアルタイム再生やUnrealでのレンダリングに使えます。

## 依存関係

- Python 3.12または3.13と、リポジトリのrequirements.txtに記載されたライブラリが必要です。FFmpeg、Git、Git LFSもPATHに追加します。Blender 5.3が必要です。Unrealで再生・レンダリングする場合はUnreal Engine 5.8を使用します。

## 実行条件

- READMEではWindows（Windows 11で確認）とレイトレーシング対応GPUを必須環境として記載しています。四面図の自動生成にはCodexへのログイン、または--api利用時のOPENAI_API_KEYが必要です。OpenAI APIを使う場合は利用料がかかると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git lfs install`を実行し、`git clone https://github.com/koiusa/Image2Mecha.git`で取得します。
2. リポジトリのルートで`python -m pip install -r requirements.txt`、続けて`python flow.py env`を実行します。
3. Demoを試す場合は`git switch Demo`、`git lfs pull`、`python flow.py status biped`を実行します。
4. `Demo/projects/biped/out/biped.blend`をBlenderで開いてモデルと骨格を確認できます。Unrealで再生する場合は`python flow.py ue biped`を実行します。
5. 原画から新しい機体を作る手順は公式の日本語ガイドREADME.ja.mdの「使い方」を参照します。

## 変更履歴

- 2027-01-01: 初回登録
