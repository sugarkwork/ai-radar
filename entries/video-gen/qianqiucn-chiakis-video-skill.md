---
name: "Chiaki Video"
genre: "video-gen"
url: "https://github.com/qianqiucn/Chiakis-video-skill"
repo: "qianqiucn/Chiakis-video-skill"
license: "MIT"
stars: 157
language: "JavaScript"
created: "2026-11-23"
updated: "2026-12-31"
forks: 13
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 49
size_kb: 93396
archived: false
flags: ["unverified"]
risk_notes: "READMEではWindowsでエンドツーエンドの動作確認済み、Linuxはレンダリング待ち行列のみ確認済みと記載。macOSでの動作状況は不明。作者の記載を独立した実測結果とは扱わない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2130286290272665609"]
fetched_at: "2027-01-01T23:29:46.356354+00:00"
---

# Chiaki Video

## 出来ること

- AIエージェントが、平面アニメーション、概念短編、解説短編、MVなどをコードでフレーム単位に制作し、動画にレンダリングするスキル。2DモーショングラフィックスとThree.jsによる3Dに対応し、Blender連携は別途導入が必要とREADMEにある。ローカルの審片室では動画を止めて対象箇所を囲み、注釈を付けてエージェントへ送れる。READMEは16:9・24fpsの720pプレビューと2560×1440マスターを説明している。

## 目的・背景

- フレームの内容をコードで指定し、同じ時刻の画面を再描画できるようにする制作ワークフロー。READMEによると、粗いプレビューで構成を確認してから仕上げに進み、変更箇所を指定して再レンダリングする設計。これらの効果はREADMEに記載された説明であり、独立検証ではない。

## 依存関係

- README記載の前提はNode.js 22以上、Python 3.10以上、ChromeまたはEdge、およびローカルでコマンドを実行できるエージェント。three.jsとGSAPが同梱される。素材ライブラリは任意で、必要な素材パックをダウンロードして利用する。

## 実行条件

- READMEではWindowsでエンドツーエンドの確認済み、Linuxではレンダリング待ち行列の一部のみ確認済み、macOSはコードがあるが動作確認状況の記載なし。縦型動画は現状非対応と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順：1) リポジトリを取得し、`python -X utf8 scripts/install.py claude` を実行する（Codexは末尾を `codex` に変更）。2) `python -X utf8 scripts/cut.py demo ../样片` でサンプルを生成する。3) エージェントに制作内容を伝える。4) 審片室でフレームを確認し、注釈を付けてフィードバックする。READMEの別コマンド例として `python -X utf8 scripts/cut.py studio ../样片` と `python -X utf8 scripts/cut.py preview ../样片 样片` が掲載されている。

## 変更履歴

- 2027-01-02: 初回登録
