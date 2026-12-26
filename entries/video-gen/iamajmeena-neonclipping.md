---
name: "NeonClipping"
genre: "video-gen"
url: "https://github.com/iamajmeena/neonclipping"
repo: "iamajmeena/neonclipping"
license: "AGPL-3.0"
stars: 3805
language: "Python"
created: "2026-11-19"
updated: "2026-12-06"
forks: 280
open_issues: 101
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 91
size_kb: 8149
archived: false
flags: ["unverified"]
risk_notes: "元投稿はMITと記載していますが、取得済みリポジトリ情報のライセンスはAGPL-3.0です。README本文にはライセンス条件の説明がなく、元投稿のMIT表記とは一致しません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Ryrenz/status/2123960091812475125"]
fetched_at: "2026-12-26T06:49:19.631134+00:00"
---

# NeonClipping

## 出来ること

- YouTube・Twitch・Kickの動画やローカルMP4から、字幕・タイトル・冒頭文付きの9:16縦型クリップを作成する。Fast modeは音声を先に解析し、候補部分だけ動画を取得して字幕付きで書き出す。Deep modeでは動画全体を取得し、映像の動きやカット密度も候補選びに使う。顔カメラとゲーム映像のレイアウト、字幕編集、SRT書き出し、ライブ配信のチャット急増箇所を使ったクリップ作成もREADMEに記載されている。

## 目的・背景

- 長時間動画から見どころを探し、縦型動画に編集する作業を自動化するツール。READMEでは、候補の選定に音量変化・声の高周波成分・文字起こしを使い、Deep modeでは映像信号も加えると説明している。README記載の処理時間は作者による特定環境での測定報告で、他環境での再現性は確認されていない。

## 依存関係

- READMEによると、字幕が利用できない場合はローカルWhisperを文字起こしに使い、候補の評価やタイトル・冒頭文の生成にはローカルOllamaモデルを使う。Balanced/Dialogueではインストール済みのGemma 4ローカル判定モデルを優先すると記載。個々の依存パッケージや対応バージョンは、提示されたREADME範囲からは確認できない。

## 実行条件

- READMEではWindows向けワンクリック設定と、Mac/Linux向けinstall.shを案内し、Docker不要と説明している。処理はローカルで行う構成で、任意のオンライン取り込み等は選択したサービスに接続する場合がある。作者の測定例はRTX 2060・16スレッドの環境。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のFast modeの流れ：動画リンクを貼るかMP4を指定する。音声を取得し、YouTube字幕を利用できればそれを使い、他のソースではローカルWhisperをフォールバックにする。音量の急増、声の高周波成分、静かな状態から大きくなる変化で候補を採点し、候補の文字起こしをローカルLLMに評価させる。選んだ区間だけ動画を取得し、字幕を焼き込んだ1080×1920クリップとして書き出す。

## 変更履歴

- 2026-12-26: 初回登録
