---
name: "QwenDive"
genre: "coding-agent"
url: "https://github.com/SSS-Sunshine/QwenDive"
repo: "SSS-Sunshine/QwenDive"
license: "MIT"
language: "Python"
created: "2026-12-26"
updated: "2026-12-27"
forks: 37
open_issues: 1
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 266
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明と性能値はプロジェクト側の記述。独立した動作検証ではない。投稿本文は別の無料API等を紹介しており、このリポジトリとの対応を確認できないため、投稿の主張は採用内容に含めていない。"
stars: 239
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/q970270495/status/2137152765621305677"]
fetched_at: "2026-12-27T14:17:46.487963+00:00"
---

# QwenDive

## 出来ること

- Windowsで画面を見ながら音声で操作するコパイロット。Alt+Dで起動し、画面上のボタンを囲んで質問すると、その横に説明を表示する。タスク実行中に対象を修正したり、停止を伝えたり、次の手順を待ち行列に入れたりできる。READMEでは、中国語と英語のオンデバイス音声認識、Windows UI Automationツリーと1080p映像を組み合わせた操作、キーボード・マウス入力を説明している。

## 目的・背景

- READMEは、作業を進めながらユーザーが介入できるWindowsコパイロットとして紹介している。クライアントはトレイでスリープ状態から始まり、起動中は画面をゲートウェイへ送信する。マイク音声はPC内に留まる一方、モデルへのリクエストには文字起こし、ウィンドウ・コントロール情報、話者スコア、最近の操作の要約が含まれると記載されている。

## 依存関係

- サーバー側はQwen4互換のvLLMを別途インストールする。READMEの手順ではPython依存パッケージをrequirements-server.txtまたはrequirements-client.txtから導入し、Windows側でFFmpegをインストールしてモデルをダウンロードする。

## 実行条件

- README記載の手順はPython 3.10–3.12を対象とする。サーバーはLinux、クライアントはWindows 10または11。既定ではHugging FaceからQwen4-35B-A3B-FP8の重みを読み込み、ローカルコピーを使う場合はMODEL_PATHを設定する。

対応言語: 音声認識は中国語と英語に対応するとREADMEに記載。ほかの機能の自然言語対応範囲はREADME本文から確認できない。（出典: https://github.com/SSS-Sunshine/QwenDive）
日本語対応: 音声認識についてREADMEに明記された対応言語は中国語と英語で、日本語対応の記載はない。日本語非対応とは断定できない。（出典: https://github.com/SSS-Sunshine/QwenDive）

## 最短手順

- リポジトリをサーバー機とWindowsクライアント機の両方にcloneする。サーバーでは.env.exampleを.envにコピーして強いQWENDIVE_TOKENを設定し、requirements-server.txtをインストール後、serve_qwen4_vlm.shとstart_gateway.shを実行する。Windowsでは.envにサーバーのホスト名と同じトークンを設定し、requirements-client.txtをインストール、FFmpegを導入してpython scripts/download_models.pyを実行し、client/start_qwendive.batを起動する。

## 変更履歴

- 2026-12-27: 初回登録
