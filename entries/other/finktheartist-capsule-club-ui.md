---
name: "Capsule Club UI"
genre: "other"
url: "https://github.com/finktheartist/capsule-club-ui"
repo: "finktheartist/capsule-club-ui"
license: "unknown"
stars: 192
language: "HTML"
created: "2026-12-06"
updated: "2026-12-07"
forks: 21
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 7231
archived: false
flags: ["unverified"]
risk_notes: "READMEはMITライセンスがソースコード、シェーダー、ステッカー、音声に適用されると述べていますが、ライセンスファイル本文は今回の入力に含まれていないため未確認です。性能値も作者のREADME記載で、独立検証はありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130844956122120328"]
fetched_at: "2026-12-28T06:34:27.839573+00:00"
---

# Capsule Club UI

## 出来ること

- READMEによると、`<capsule-*>`形式のWeb Componentsとして、レーティング抽選、トグル、ファイルドロップ、選択UI、進捗表示、アクション起動の6種類をHTMLページに追加できます。各コンポーネントのDOMイベント、イベント詳細、メソッド、サイズや表示制御用属性も説明されています。透明または単色背景のPNGから、ステッカー画像を生成するPythonスクリプトも含まれます。

## 目的・背景

- 一般的なWebコントロールを、カプセル玩具風の3D UIとしてページに組み込むためのリポジトリです。READMEは、Three.js、WebGL2のMRTインク描画、ホログラム風ステッカー、効果音を特徴として挙げています。

## 依存関係

- READMEではThree.js `0.170.0`をimport map経由で利用すると説明しています。カスタムステッカー生成スクリプトにはPythonと`pillow`、`numpy`が必要と記載されています。

## 実行条件

- READMEの導入例ではES moduleを読み込むscriptタグをHTMLに追加します。ローカル実行例はリポジトリをcloneし、`python3 -m http.server 8080`で配信する手順です。READMEはWebGL2 MRTを描画方式として挙げています。対応環境の詳細な一覧はREADMEにありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、ページへ`<script type="module" src="https://finktheartist.github.io/capsule-club-ui/capsule-club.js"></script>`を追加し、`<capsule-toggle id="myToggle" height="420"></capsule-toggle>`を配置します。`myToggle`に`change`イベントリスナーを付けると、状態変更時のイベント詳細を受け取れます。独自ステッカーは、PNGを入力にして`python3 tools/make-sticker.py artwork.png stickers/my-character.webp`を実行する手順がREADMEにあります。

## 変更履歴

- 2026-12-28: 初回登録
