---
name: "Mule Create"
genre: "3d-motion"
url: "https://github.com/felixbfx/MuleCreate"
repo: "felixbfx/MuleCreate"
license: "GPL-3.0"
stars: 136
language: "Python"
created: "2026-11-16"
updated: "2026-12-12"
forks: 13
open_issues: 8
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 33
size_kb: 39003
archived: false
flags: ["unverified"]
risk_notes: "Alpha版で不具合があり得るとREADMEに記載。Windows版はテスト済み、Linuxはソース実行でほとんど未テスト、macOSは未テスト。Sceneファイル形式はAlpha間で変わる場合がある。README内の実例は作者の説明であり、独立した再現確認はしていない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/CY160909/status/2129917977654882480"]
fetched_at: "2027-01-02T10:32:24.624006+00:00"
---

# Mule Create

## 出来ること

- 3D空間に配置した平面、曲面、インポートしたメッシュ上、または空間上に線を描く。線から面、曲面、ロフト、押し出しを作成し、点・辺・面の編集、対称化、配列、グループ化ができる。注釈にはテキスト、画像、動画、スケッチ、矢印を添付できる。Sketch Briefとしてシーン画像、注釈、USDシーン、作業ルールをまとめて書き出し、HoudiniまたはBlenderでAIにオブジェクトを再構築させる。Mule起動中はローカルMCPサーバー経由でAIがシーンを参照できる。これらはREADMEの機能説明で、個別環境での実用性は未確認。

## 目的・背景

- 技術的な3Dスケッチを行い、形状の線、注釈、参考資料をSketch BriefにまとめてAIへ引き継ぐアプリ。READMEでは、一般的な画像参照ではなく3D空間の構造を描いて伝える用途として説明されている。

## 依存関係

- Windowsの配布版は展開後に `Mule\Mule.exe` を起動し、Python不要。ソース実行はWindowsでPython 3.14の仮想環境とrequirements.txtを使用。Linuxはstart.shがuvを使い、プロジェクト内にPython 3.14をセットアップする。OpenGL 3.3対応GPUが必要。Reviewの音声文字起こし機能は別途faster-whisperをローカルでセットアップし、Python 3.10–3.13と約2–4 GBのダウンロードが必要とREADMEに記載。

## 実行条件

- README記載の対応・確認状況はWindows配布版がテスト済み、Linuxはソース実行でほとんど未テスト、macOSは未テスト。Windowsのソース実行はPython 3.14と初回のインターネット接続が必要。Linuxも初回にインターネット接続が必要。GPUはOpenGL 3.3対応が必要。UI言語は英語・ドイツ語。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順: 1) Muleでスケッチし、重要箇所に注釈を付ける。2) `Brief → Export Sketch Brief`（Ctrl+E）を選び、作成内容を一文で記入して出力先を選ぶ。3) 書き出したbriefフォルダでAIアシスタントを起動し、briefとMCPエントリを使って作業させる。Muleの既定レシピは作る対象を示す軽量briefで、作り方を固定しないとREADMEは説明している。

## 変更履歴

- 2027-01-02: 初回登録
