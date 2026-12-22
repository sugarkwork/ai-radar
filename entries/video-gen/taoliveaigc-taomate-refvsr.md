---
name: "TaoMate-RefVSR"
genre: "video-gen"
url: "https://github.com/TaoLiveAIGC/TaoMate-RefVSR"
flags: ["unverified"]
risk_notes: "ライセンス条件は取得情報から確定できない。READMEによれば動きのある小さな文字は変化する場合がある。 GitHub APIでライセンスを確認できていません。"
repo: "TaoLiveAIGC/TaoMate-RefVSR"
stars: 96
forks: 8
open_issues: 1
size_kb: 280034
language: "Python"
created: "2026-12-04"
updated: "2026-12-17"
archived: false
license: "unknown"
commits_30d: 17
commits_90d: 17
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/VFXDESK/status/2134433759877615683"]
fetched_at: "2026-12-21T14:15:55.586039+00:00"
---

# TaoMate-RefVSR

## 出来ること

- 参照写真を使い、480p動画を2段階で2Kに拡大する。作者は商品ラベルや刻印の比較例を掲載している。3倍のローカル作例では2560×1440を使用。文字の保持は保証されない。

## 目的・背景

- 動きの良い生成動画を維持しながら、ぼやけた商品ラベルなどの細部を参照写真で補う。作者による比較では、手法間で参照写真の有無や前処理、エンコード条件が異なる。

## 依存関係

- ComfyUIの専用ノード、対応するH3 Ref2VAのベースディレクトリ、RefVSRの重みと設定が必要。作例ZIPには重みを含まない。

## 実行条件

- READMEではNVIDIA GPU 1台でのComfyUI実行を案内している。追加の重みと設定は3.86 GB、ベースを新規取得する場合は約144 GB追加。必要VRAMは添付資料では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. [comfyuiブランチ](https://github.com/TaoLiveAIGC/TaoMate-RefVSR/tree/comfyui#comfyui)のノードを導入し、対応するベースとRefVSRの重み・設定を用意する。
2. [Tea作例](https://raw.githubusercontent.com/TaoLiveAIGC/TaoMate-RefVSR/demo/examples/tea-1550/Tea-1550-ComfyUI.zip)を展開し、input/の3ファイルをComfyUI/input/にコピーする。
3. workflows/Tea.jsonをキャンバスに読み込み、Runを押す。

## 変更履歴

- 2026-12-22: 初回登録
