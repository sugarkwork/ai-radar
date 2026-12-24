---
name: "Guanmo Studio"
genre: "video-gen"
url: "https://github.com/guanmo-ai/guanmo-studio"
repo: "guanmo-ai/guanmo-studio"
license: "MIT"
stars: 122
forks: 25
open_issues: 1
size_kb: 60917
language: "HTML"
created: "2026-11-18"
updated: "2026-11-22"
archived: false
commits_30d: 0
commits_90d: 11
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Leviwoyun/status/2123257982008119583"]
fetched_at: "2026-12-24T14:58:17.651490+00:00"
---

# Guanmo Studio

## 出来ること

- 動画テンプレートを使い、設定や素材を差し替えて短編動画を制作できる。READMEは、カードが展開・回転して主役に焦点を当てる15秒のテンプレート、7秒の「デジタル地平線」テンプレートを紹介している。プレビュー、キーフレーム確認、草稿・高解像度動画の書き出し、編集用の画面・音声素材パック出力にも対応すると説明されている。

## 目的・背景

- READMEでは、好みの動画テンプレートに内容を入れて短編を作るためのツールとして紹介されている。プロジェクトは0.1プレビュー段階で、ローカルテンプレートは横版と記載されている。

## 依存関係

- README記載の基本要件はNode.js 22以上、Python 3.10以上、FFmpeg（ffprobeを含む）。`npm ci`、`npm run setup`で依存関係と対応ブラウザーを準備する手順がある。Linuxでは必要に応じて`npm run setup -- --with-deps`を使う。DockerとCompose v2を使った一括書き出し手順も掲載されている。

## 実行条件

- macOS（Apple Silicon）はビルド、ウェブ作業台、動画書き出しの実測通過とREADMEに記載。WindowsとLinuxはソフトウェアレンダリングでのCI通過が記載され、Windowsの実GPUとCtrl+C、Windowsホスト上のDockerは未確認とされている。Windows/LinuxでGPUやWebGLに問題がある場合は`STUDIO_GL=software`へ切り替えられるが、CPUレンダリングは遅くなるとの説明がある。ウェブ作業台はローカル実行が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/guanmo-ai/guanmo-studio.git`で取得し、リポジトリへ移動する。2. `npm ci`、`npm run setup`、`npm run doctor -- --render --probe`を実行する。3. サンプル動画を書き出すには`npm run update -- studio-demo --final`を実行する。独自動画は`examples/styled-starter`を複製して設定を編集し、`npm run update -- my-project --draft`または`npm run update -- my-project --final`で書き出す。

## 変更履歴

- 2026-12-24: 初回登録
