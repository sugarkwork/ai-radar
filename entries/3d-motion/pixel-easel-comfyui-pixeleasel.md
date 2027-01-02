---
name: "ComfyUI-PixelEasel"
genre: "3d-motion"
url: "https://github.com/pixel-easel/ComfyUI-PixelEasel"
repo: "pixel-easel/ComfyUI-PixelEasel"
license: "Apache-2.0"
stars: 7
language: "Python"
created: "2026-12-30"
updated: "2027-01-01"
forks: 3
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 8746
archived: false
flags: ["unverified"]
risk_notes: "元投稿の抜粋は候補リポジトリと無関係な話題を含み、該当リポジトリの紹介根拠にはなりません。この登録内容は添付された公式READMEに基づきます。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/twryunosuke/status/2138838321761841282"]
fetched_at: "2027-01-02T03:04:23.070474+00:00"
---

# ComfyUI-PixelEasel

## 出来ること

- ComfyUIでGNM Studioを使い、動画の顔を読み込んで表情や頭部の動きを編集し、画像・動画・フレーム・モーションを出力できます。深度、法線、マスク、顔パーツ、ランドマークのマップも出力できます。READMEによると、頭部モデルは髪・胴体・手を含まず、動画では顔が1人で明瞭に見えることが前提です。入力動画の唇の動きを引き継ぎ、入力した文章を読み上げる機能ではありません。

## 目的・背景

- READMEでは、動画の演技や表情をComfyUI内で変更し、別の動画モデルをガイドする素材や深度・法線・ランドマーク等のマップを作る用途を掲げています。例にあるMiniMax H3は別の動画モデルで、このノードパックには含まれません。

## 依存関係

- ComfyUIとPython 3.11以降が必要です。READMEは追加要件を同梱requirements.txtからComfyUI付属のPythonでインストールする手順を示しています。初回にGNMモデル（54 MB）、写真または動画の読み込み時に別ファイル（33 MB）をダウンロードすると記載されています。

## 実行条件

- README記載の導入手順はComfyUI/custom_nodesでリポジトリをcloneし、requirements.txtをComfyUIのPythonでインストールしてからComfyUIを再起動する方法です。Windows portable版ではpython_embeded\\python.exeを使う例が示されています。長い動画や大きな画像、マップ出力には多くのメモリが必要となる場合があり、短い区間・低いフレームレート・小さい画像サイズを使う案内があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI/custom_nodesにリポジトリをcloneします。
2. ComfyUI付属のPythonでリポジトリ内のrequirements.txtをインストールし、ComfyUIを再起動します。
3. ComfyUIのPixelEaselカテゴリからGNM Studioを追加し、顔が1人写った動画を接続してRead videoを実行します。
4. タイムライン上の時点と顔を選んで表情・動きを編集し、出力範囲と形状を選んでRunを実行します。

## 変更履歴

- 2027-01-02: 初回登録
