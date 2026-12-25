---
name: "reverse-video"
genre: "coding-agent"
url: "https://github.com/kelano86/reverse-video"
flags: ["unverified"]
risk_notes: "Demucs htdemucsの重みのライセンスはREADMEで不明確とされている。リポジトリのMITライセンスは外部モデルの重みに一律適用されない。動画や音声の分析精度には制限があり、実用・再現性は独立確認していない。"
repo: "kelano86/reverse-video"
stars: 112
forks: 23
open_issues: 0
size_kb: 1842
language: "Python"
created: "2026-11-09"
updated: "2026-12-01"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Y0urDumble/status/2135908862586691673"]
fetched_at: "2026-12-25T02:31:57.532235+00:00"
---

# reverse-video

## 出来ること

- 動画のカット、字幕、カメラ移動、配色、音声などを分析し、12節のteardown.mdとstyle.jsonを出力する。各記述をmeasured / heard / seen / inferredに分類する。作者によると、同一作者の3〜5本を入力すると共通スタイルと個別の内容を分けて分析できる。

## 目的・背景

- 編集テンポや画面構成を測定して、自分の動画制作に活用するためのツール。作者は自身の動画を使った分析例をREADMEから参照している。低フレームレート素材の一部のジャンプカットや短い効果音は検出できない場合があり、フォントは目視による近似となる。

## 依存関係

- Git、uv、FFmpeg、Node.js、Python 3.12とrequirements.txtのパッケージを使用する。分析にはOpenCV、faster-whisper、RapidOCR、Demucs、AST、CLAPなどを利用する。外部モデルは初回実行時などに取得される。

## 実行条件

- READMEにはmacOSとWindowsの導入手順がある。Claude Code、またはSKILL.mdを読み画像を確認できる別のエージェントが必要。作者によるとローカル実行にアカウントやAPIキーは不要で、モデル取得には約3 GBを要する。Instagramの取得で認証が必要な場合はローカルファイルを入力できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Git、uv、FFmpeg、Node.jsを用意する。2. リポジトリをClaude Codeのskillsディレクトリにcloneする。3. uvでPython 3.12の仮想環境を作り、README記載の依存パッケージをインストールする。4. scripts/doctor.pyで環境を確認する。5. Claude Codeで reverse <link> または reverse <local-file-path> を指定する。

## 変更履歴

- 2026-12-25: 初回登録
