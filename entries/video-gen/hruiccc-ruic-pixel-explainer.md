---
name: "RuiC Pixel Explainer"
genre: "video-gen"
url: "https://github.com/HRuiCcc/RuiC-pixel-explainer"
repo: "HRuiCcc/RuiC-pixel-explainer"
license: "unknown"
stars: 125
language: "JavaScript"
created: "2026-10-09"
updated: "2026-11-01"
forks: 14
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 21
size_kb: 27159
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはGitHub APIでunknown。利用条件は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/dextune/status/2121762607245766965"]
fetched_at: "2026-12-16T18:46:10.202066+00:00"
---

# RuiC Pixel Explainer

## 出来ること

- 公式READMEでは、口播文案（一句一行）から、配音付きの20秒級MP4（1920×1080、30fps）、編集可能な工程、キーフレームを生成するパイプラインとして説明されている。コード描画ルートでは、Canvas上でシーンや字幕を時間に応じて描き、逐フレームで出力する。画像生成ルートでは、参照画像からキャラクター素材を用意する。READMEは同一フレームの再取得でバイト列が一致することを決定性の要件として述べている。これらはREADMEの説明であり、独立した動作確認ではない。

## 目的・背景

- READMEは、知識をピクセルゲーム風の動作として見せる講解動画の制作を目的としている。動画を文生動画モデルで生成するのではなく、時間に応じてコードで描画・合成する方式と説明している。

## 依存関係

- README記載のコード描画ルートでは、PythonによるローカルHTTPサーバー、Node.jsのスクリプト、ffmpegを使う手順がある。配音は利用者が用意するHTTP APIまたはローカルTTSコマンドを使うか、既存音声を指定する。画像生成ルートはホスト側の画像生成機能を前提とし、生成済み素材を登録するPythonスクリプトを案内している。

## 実行条件

- READMEのコード描画ルートの例では、テンプレートをコピーし、episode.jsonを編集してから python3 serve.py --port 8778 --open でプレビューする。続けて配音・実時間計測、静止画確認、render_episode.mjsによる逐フレーム書き出しを行う。例では出力を1920×1080、30fpsに設定している。環境ごとの依存関係や実行成功は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのコード描画ルート例：1) assets/cinematic-templateを作業用ディレクトリへコピーする。2) episode.jsonのテーマ、配色、発話区間、字幕を編集する。3) python3 serve.py --port 8778 --open でローカルプレビューを起動する。4) 配音バックエンドを用意し、voice_track.py --check で確認後、行ごとの音声を生成して実時間を測る。5) stills.mjsで静止画を確認する。6) render_episode.mjsで音声とともにMP4を書き出す。パスや配音バックエンドは利用環境に合わせて設定する。

## 変更履歴

- 2026-12-16: 初回登録
