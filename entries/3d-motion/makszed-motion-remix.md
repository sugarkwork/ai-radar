---
name: "Motion Remix"
genre: "3d-motion"
url: "https://github.com/MaksZeD/motion-remix"
repo: "MaksZeD/motion-remix"
license: "MIT"
stars: 51
language: "Python"
created: "2026-12-13"
updated: "2026-12-13"
forks: 4
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 13805
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿抜粋はAstraが32本の動画から104クリップを選んで混剪したと述べるが、対象リポジトリのREADMEは画像フォルダからモーションシーケンスを生成する説明であり、Astra連携や動画選択機能を記載していない。 元投稿の「GPT-6.3 Astraによる動画の選択・混剪」とREADMEの機能説明は一致しない。READMEが説明するのは画像フォルダからのモーションシーケンス生成で、Astra連携や32本の動画からの選択機能は記載されていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/wquguru/status/2133100376341582130"]
fetched_at: "2026-12-26T07:46:20.939990+00:00"
---

# Motion Remix

## 出来ること

- 画像フォルダから、キネティックタイポグラフィ、検索バー、プリントのスタック、グラデーションのアウトロを含む29.48秒のモーションシーケンスを生成する。Pythonで各フレームを描画し、C++レンダラーでスタジオを描画、FFmpegで1920×1080・25fpsのMP4を書き出す。画像、テキスト、配色、音声、フレーム単位の描画関数を変更できる。

## 目的・背景

- Apparaのモーションデザイン作例を参考に再構成したテンプレート。READMEによると、X掲載版とは写真と音声が異なり、それらのファイルはテンプレートに含まれない。

## 依存関係

- READMEに記載されたローカル実行要件はPython 3.12、`c++`で利用可能なC++14コンパイラ、libx264付きFFmpeg。Python依存パッケージは`requirements.txt`からインストールする。

## 実行条件

- READMEはmacOSまたはLinuxのシェルでのローカル手順と、Colabノートブックでの実行方法を案内している。初回実行時にラスタライザーをコンパイルし、セットアップ後のローカルレンダラーはオフラインで動作すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Colabではノートブックを開き、セルを順に実行する。ローカルではREADMEの手順に従い、Python 3.12の仮想環境を作成して有効化し、`python -m pip install -r requirements.txt`を実行する。続けて`python film.py --preview 36 201 326 442 565 710`でプレビューし、`python film.py -o remix.mp4`で出力する。

## 変更履歴

- 2026-12-26: 初回登録
