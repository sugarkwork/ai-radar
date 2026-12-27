---
name: "ReelMimic"
genre: "video-gen"
url: "https://github.com/edenfunf/reelmimic"
repo: "edenfunf/reelmimic"
license: "MIT"
stars: 2099
language: "JavaScript"
created: "2026-09-28"
updated: "2026-11-21"
forks: 150
open_issues: 35
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 43840
archived: false
flags: ["unverified"]
risk_notes: "機能・作例・所要時間は作者のREADME記載で、独立した実測ではありません。READMEではUI対応言語を英語・繁体字中国語・簡体字中国語の3言語と説明し、日本語READMEへのリンクも掲載していますが、日本語UI対応は確認できません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cryptowluha/status/2132179698633568379"]
fetched_at: "2026-12-27T02:26:12.594928+00:00"
---

# ReelMimic

## 出来ること

- 参照動画を分析し、編集リズム、ショットの長さ、トランジション、構図、色、カメラ移動などをもとに、新しい2Dアニメーションを制作するAIエージェント向けのオープンソースツールです。READMEでは、最大6エージェントによる分担、制作前のプラン確認、完成ショットのレビューと修正支援を説明しています。ベクター／モーショングラフィックス、水彩、クレヨン、ピクセルアート、切り絵、ホワイトボード、アニメセルの7種類の描画エンジンを掲載。実写や実在人物の映像制作には対応せず、参照動画の映像・キャラクター・素材を再利用しないと作者は説明しています。

## 目的・背景

- 好きな動画の制作手法や編集スタイルを参考にしながら、独自のキャラクターやストーリーによる2D動画を作る用途として紹介されています。参照動画はファイル、録画、YouTubeリンクから指定でき、制作前に分析結果とプランを確認する流れです。

## 依存関係

- Node.js 22.18以上、Python 3.10以上、FFmpeg、Chrome、およびログイン済みのClaude CodeまたはCodex CLIが必要とREADMEに記載されています。音声・素材用の追加APIキーは任意です。

## 実行条件

- README記載の導入手順はリポジトリをcloneし、Windowsではinstall.bat、その他ではinstall.shを実行した後、start.batまたはstart.shで起動する方法です。作者は主にWindowsでテストしたとし、macOSとLinuxは動作する想定だがテストが少ないと説明しています。AI処理は利用者自身のClaude CodeまたはCodexの利用枠を消費すると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載の依存環境を用意してリポジトリをcloneし、installスクリプトを実行します。
2. startスクリプトで起動します。
3.画面で参照動画またはリンクを指定し、作りたい内容を入力してClaude CodeかCodexを選びます。
4.分析とプランを確認・調整し、必要な素材や歌詞を入力またはスキップして制作を開始します。
5.完成後、動画の該当時刻にコメントして修正点を伝えます。

## 変更履歴

- 2026-12-27: 初回登録
