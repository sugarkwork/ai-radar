---
name: "pi-video — NoTensorStrata fork"
genre: "video-gen"
url: "https://github.com/fgroo/pi-video"
repo: "fgroo/pi-video"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿が示す対象URLはfgroo/pi-videoだが、READMEのGitHub導入例はapetersson/pi-videoを指定している。README冒頭も後者を上流としている。 公開下書き。READMEのインストール先は apetersson/pi-video であり、対象の fgroo/pi-video と異なる。GitHub・npmの公開後に利用可能と記載されている。対象forkの配布状況、RDNA2向け量子化・メモリ予約の詳細は添付READMEでは確認できない。実用・再現性は未確認。"
stars: 0
forks: 0
open_issues: 0
size_kb: 42
language: "JavaScript"
created: "2026-12-07"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134531001795666231"]
fetched_at: "2026-12-21T08:08:17.206721+00:00"
---

# pi-video — NoTensorStrata fork

## 出来ること

- 動画ファイルをpiで読み、選択中のモデルが動画入力に対応していれば次のリクエストに動画を添付する。OpenAI互換Chat Completionsのvideo_urlと、llama.cppのinput_videoに対応するとREADMEは説明する。映像のみを送信し、音声は除去する。対応拡張子はMP4、MOV、M4V、WebM、MKV、AVI。

## 目的・背景

- NoTensorStrataのStrata serve環境でQwen 4に動画入力を提供するためのfork。モデルの登録情報と選択中のエンドポイントの/modelsを照合する。明示的なvideo: falseは動画入力を無効にする。モデル切替時には対応条件を再確認し、送信できない動画には省略理由を付ける。

## 依存関係

- Node.js 22.19.0以上、pi 1.x、ffmpegが必要。READMEではpi 1.0.0で検証したと記載。ffmpegはPATHに配置するか、PI_VIDEO_FFMPEGで指定する。npmにはffmpegを同梱しない。

## 実行条件

- 元動画は256 MiB未満。サーバー側の動画デコードが必要。動画は最大辺640px、H.264/yuv420pに正規化し、全再生時間を維持する。フレーム抽出はサーバー設定に依存する。その他のAPI系統には追加の転送アダプターが必要。OS別のffmpeg導入例はmacOS、Debian/Ubuntu、Windows。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js、pi、ffmpegを準備する。Windows向けffmpeg導入例は `winget install Gyan.FFmpeg`。導入後はpiを再起動する。
2. README掲載のGitHub公開後の手順は `pi install git:github.com/apetersson/pi-video`。対象forkの導入先としては未確認。npm公開後の例は `pi install npm:pi-video`。
3. piで `/reload` を実行する。
4. 動画入力対応モデルを選択し、動画ファイルを読み込ませる。

## 変更履歴

- 2026-12-22: 初回登録
