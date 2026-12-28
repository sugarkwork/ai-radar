---
name: "ComfyUI-H3-LongVideo"
genre: "video-gen"
url: "https://github.com/official-imvoiid/ComfyUI-H3-LongVideo"
repo: "official-imvoiid/ComfyUI-H3-LongVideo"
license: "GPL-3.0"
stars: 10
language: "Python"
created: "2026-12-08"
updated: "2026-12-08"
forks: 2
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 169
archived: false
flags: ["unverified"]
risk_notes: "機能・制限はREADMEの記載に基づき、独立した実機検証はありません。長尺化でパート間の人物の変化やジャンプが生じる場合があるとREADMEに記載されています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/aiaicreate/status/2130466094221783101"]
fetched_at: "2026-12-28T21:39:29.570732+00:00"
---

# ComfyUI-H3-LongVideo

## 出来ること

- READMEによると、MiniMax H3で2〜15秒のパートを生成して結合し、任意の長さの動画を作るComfyUIノードです。横長・縦長・正方形・カスタムサイズに対応し、参照画像0〜9枚、動画0〜3本、音声0〜3本、またはテキストのみを入力できます。先頭・末尾フレームの指定、保存先の選択、中断した実行で完成済みパートを再利用する機能も記載されています。長尺動画ではパート間で人物が変化したり、つながりにジャンプが出たりする場合があります。

## 目的・背景

- 短い動画パートを順に生成して結合し、長いMiniMax H3動画を作るためのComfyUIカスタムノードです。

## 依存関係

- README記載の要件は、MiniMax H3ノード（`MiniMaxH3ReferenceToVideo`、`MiniMaxH3AddGuide`）を備えた最近のComfyUI、MiniMax H3 ref2vaモデル、Qwen3-VLテキストエンコーダー、H3動画・音声VAEです。ノード自体に追加のカスタムノードやpipパッケージは不要とされています。GGUFサンプルワークフローには、MiniMax H3対応のGGUFローダーノードパックが必要です。

## 実行条件

- READMEでは、フォルダーを`ComfyUI/custom_nodes/`へコピーしてComfyUIを再起動する手順を案内しています。動画の保存先は既定で`ComfyUI/output/h3_long/<job_name>/`、または指定した保存先の下の`<job_name>/`です。変更した設定で同じ`job_name`を使うとパートが上書きされるため、モデルを変える場合は新しい`job_name`を使うよう記載されています。READMEは、ComfyUIプロセスが書き込める場所を保存先にできる一方、ComfyUIを信頼できない利用者に公開しないよう注意しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `num_images`、`num_videos`、`num_audios`と先頭・末尾フレームのスイッチを設定します。2. 参照ファイル、プロンプト、`total_seconds`、`aspect`、`quality`を設定します。3. まずDraft品質で5秒の動画を試します。参照タグは、プロンプトに`<Picture 1>`、`<Video 1>`、`<Audio 1>`がすでに含まれていない場合に自動追加されます。

## 変更履歴

- 2026-12-28: 初回登録
