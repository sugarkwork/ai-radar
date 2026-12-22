---
name: "Game Workshop（游戏工坊）"
genre: "other"
url: "https://github.com/95276657ccc/game-workshop"
repo: "95276657ccc/game-workshop"
license: "MIT"
stars: 14
language: "JavaScript"
created: "2026-12-12"
updated: "2026-12-13"
forks: 4
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 135140
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、剣の例に使われている朱雀テクスチャの提供元ライセンスは未確認とされています。商用利用前に条件を確認するか、自分のテクスチャに置き換えてください。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2135163658519122141"]
fetched_at: "2026-12-22T09:18:36.082646+00:00"
---

# Game Workshop（游戏工坊）

## 出来ること

- READMEによると、ブラウザー上で2Dピクセルエフェクトやキャラクターアニメーションを編集し、PNG画像、アニメーション画像、ゲームエンジン向け形式などへ書き出せます。編集とレンダリングはローカルで行うと説明されています。

## 目的・背景

- 2Dゲーム向けのピクセルエフェクトやキャラクターアニメーションを制作・調整し、ゲームエンジンで利用できる形式に出力するためのツールです。

## 依存関係

- 編集用途ではNode.js 24が必要です。READMEでは、エディターの利用とPNG画像アトラスの出力には `npm install` やFFmpegは不要とされています。GIFやアニメーションWebPの出力にはFFmpegが必要です。CLIで画像ファイルを直接読み込む場合はPython 3とPillow、動画を読み込む場合は `ffmpeg` と `ffprobe` が必要です。

## 実行条件

- Windowsでは配布ZIPを解凍して `启动游戏工坊.bat` を実行します。Windows、macOS、Linuxでは、リポジトリのルートから `node tools/game-workshop/server.mjs --host 127.0.0.1 --port 8770` を実行し、READMEに記載されたローカルアドレスをブラウザーで開きます。ポートを変更した場合は、起動コマンドとブラウザーアドレスの両方を合わせます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、「我的作品」から「破晓神谕」を検索して編集画面を開き、音効編集で「圣剑落地」のトリガーを確認します。別の音効の音量を0にして全体を試聴し、調整後に保存して別名保存します。「导出 → 导出选中图层 → 序列帧（图集 + JSON）」からZIPを書き出します。CLIでは、リポジトリのルートで `node tools/game-workshop/cli.cjs list eightfold-prison`、`inspect swords/eightfold-prison`、`render swords/eightfold-prison --out ./sword-demo` を実行する例が掲載されています。

## 変更履歴

- 2026-12-22: 初回登録
