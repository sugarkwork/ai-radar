---
name: "HIGH TIDE"
genre: "3d-motion"
url: "https://github.com/flxrnc/high-tide"
repo: "flxrnc/high-tide"
license: "unknown"
stars: 0
language: "Python"
created: "2026-12-14"
updated: "2026-12-14"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 13724
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは取得済み情報で確認できず不明。README記載のレンダリング条件や手順は作者の説明で、独立した実機検証はしていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/flxrnc/status/2132551236650250669"]
fetched_at: "2026-12-26T13:56:45.610898+00:00"
---

# HIGH TIDE

## 出来ること

- 作者のREADMEによると、PythonとOpenGL/GLSLでゲーム風のアニメーション短編を生成し、静止画、プレビュー、全編のレンダリング、映像の確認・結合を行えます。建物、魚の鱗やひれ、水、UI、音楽もコードから生成すると説明されています。

## 目的・背景

- 鯉が噴水から水没した街を通り、屋根を越えて戻る99秒の短編を制作するプロジェクトです。READMEでは操作入力のあるゲームではなく、ショップやカーソルなどをスクリプトで再現したプレイ演出と説明しています。

## 依存関係

- READMEの初回手順は、リポジトリをcloneした後にPythonの仮想環境を作成し、requirements.txtの固定パッケージをインストールします。個別の依存パッケージ名・版は、提示されたREADME本文には記載されていません。

## 実行条件

- README記載の条件は64-bit Windows、Python 3.14、デスクトップOpenGL 4.5対応のNVIDIA GPUです。動画書き出しにはH.264 NVENCが必要で、フルビルド用に約16 GBの空き容量を案内しています。参照ビルド環境はRTX 4060 Ti 8 GB VRAM。フォントはWindows Fontsディレクトリから読み込みます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PowerShellでリポジトリを開き、READMEの例に沿って仮想環境を作成、requirements.txtをインストールし、`build.py stills --width 1920 --at 0.18 27.5 63.18 82.4`を実行します。続けて`build.py preview --width 1920 --samples 1 --takes 9`で27〜30秒のプレビューを作成できます。ショット変更では対象のGLSLを編集し、stillsで確認後、`build.py render --takes 20 21 --redo`などで該当テイクを再生成する手順を説明しています。

## 変更履歴

- 2026-12-26: 初回登録
