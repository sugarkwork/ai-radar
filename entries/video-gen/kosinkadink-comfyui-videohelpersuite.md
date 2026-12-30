---
name: "ComfyUI-VideoHelperSuite"
genre: "video-gen"
url: "https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite"
repo: "Kosinkadink/ComfyUI-VideoHelperSuite"
license: "GPL-3.0"
stars: 1991
language: "Python"
created: "2023-09-23"
updated: "2026-12-17"
forks: 418
open_issues: 360
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 809
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/RealMarvelX/status/2125836109984707037"]
fetched_at: "2026-12-30T22:38:56.860887+00:00"
---

# ComfyUI-VideoHelperSuite

## 出来ること

- 動画や画像シーケンスを読み込み、フレームレート変更、サイズ調整、フレーム数上限、先頭からのスキップ、一定間隔での選択を設定できます。画像群を動画にまとめ、任意の音声入力を付けたり、ループや往復再生を設定したりできます。潜在表現や画像のバッチ分割・結合などのユーティリティノードも含まれます。

## 目的・背景

- READMEでは、ComfyUIの動画ワークフロー向けノード群として説明されています。

## 依存関係

- READMEは高度なプレビューの動画変換にffmpegを使うと記載しています。

## 実行条件

- READMEに具体的なOS、Python版、ComfyUI版などの対応条件は記載されていません。高度なプレビューは設定画面で「VHS Advanced Previews」を有効にして使う手順が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 動画を読み込むにはLoad Videoノードを使い、必要に応じてforce_rate、force_size、frame_load_cap、skip_first_frames、select_every_nthを設定します。画像列はLoad Image Sequenceで読み込めます。出力はVideo Combineに画像列を接続し、frame_rate、format、filename_prefixなどを設定します。動画形式を追加する場合は、READMEの例に沿ってvideo_formatsフォルダーへJSON設定を追加します。

## 変更履歴

- 2026-12-30: 初回登録
