---
name: "Retro motion graphics film, drawn in code"
genre: "video-gen"
url: "https://github.com/keemfinity/retro-motion-film"
repo: "keemfinity/retro-motion-film"
license: "MIT"
stars: 14
language: "Python"
created: "2026-12-19"
updated: "2026-12-19"
forks: 1
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 16940
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、同梱MP4のオリジナル音源は権利者に帰属し、MITライセンスの対象外。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138387153239642553"]
fetched_at: "2026-12-31T07:51:10.930808+00:00"
---

# Retro motion graphics film, drawn in code

## 出来ること

- HTML CanvasとJavaScriptで、ハーフトーンのポップアートからディザ加工のピクセルアートへ移り変わる36秒のモーション映像を描画・再生する。README記載の作品仕様は1920×1080。動画ファイルの書き出しにも対応する。描画ツールにはインクの輪郭、ハーフトーンドット、斜線影、ディザ処理、立体文字が含まれる。

## 目的・背景

- 既存のプロモーション映像をコードで再現したプロジェクトで、READMEは再現の許可を得たと説明している。ロゴ、製品名、キャラクターの目は代替素材。

## 依存関係

- ブラウザーで再生する場合はChromeを使用する。動画書き出しにはNode.js、ffmpeg、ChromeまたはEdgeが必要で、READMEによると追加パッケージのインストールは不要。音声生成スクリプトにはPythonとnumpyが必要。ナレーション音声生成の最初のスクリプトはWindows限定。

## 実行条件

- 再生は`index.html`をChromeで開く。動画書き出しは`node render.mjs --jobs 6`に続けて`node encode.mjs`を実行し、`out/rebuild.mp4`を生成する。ブラウザーが自動検出されない場合は、`CHROME`環境変数に実行ファイルのフルパスを設定する。音声ファイルがなければ出力は無音。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、`index.html`をChromeで開いてPlayを押す。動画を書き出す場合はNode.js、ffmpeg、ChromeまたはEdgeを用意し、`node render.mjs --jobs 6`、`node encode.mjs`の順で実行する。

## 変更履歴

- 2026-12-31: 初回登録
