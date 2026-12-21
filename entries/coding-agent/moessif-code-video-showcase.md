---
name: "code-video-showcase"
genre: "coding-agent"
url: "https://github.com/Moessif/code-video-showcase"
repo: "Moessif/code-video-showcase"
license: "MIT"
flags: ["unverified"]
risk_notes: "READMEには完成デモ動画はなく、記載された手順の実用性・再現性は独立確認していません。決定論的レンダリングや他環境での同一フレーム生成はREADME上の説明です。"
stars: 651
forks: 61
open_issues: 2
size_kb: 8722
language: "JavaScript"
created: "2026-10-24"
updated: "2026-10-28"
archived: false
commits_30d: 0
commits_90d: 9
commit_cadence: "monthly"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/RealMarvelX/status/2134592395190636639"]
fetched_at: "2026-12-21T03:11:38.396703+00:00"
---

# code-video-showcase

## 出来ること

- READMEによると、HTML/Canvas/SVG/Three.jsで映像フレームを描き、Python（numpy/scipy）で音を合成し、PlaywrightとFFmpegで組み立てるAgent Skillです。61秒を標準例とするスタイル紹介動画の構成、11種類のスタイルレシピ、カード演出、テンプレート、QAチェックリストを含むと説明されています。生成モデルは使わない構成とされています。

## 目的・背景

- 作者は、実在する61秒のショーケースを分析して構成や演出のレシピをまとめたと説明しています。READMEには完成デモ動画はリポジトリに含まれないと明記されています。

## 依存関係

- READMEに記載された制作環境はNode.js 20以上、Playwright/Chromium、FFmpeg、Pythonのnumpyとscipy、およびローカルフォントです。クロスプラットフォームのセットアップ手順は `references/render-pipeline.md` を参照するよう案内されています。

## 実行条件

- READMEの標準目標は1920×1080、30 fps、61秒（1830フレーム）、H.264と48 kHzステレオAACです。これらはREADMEに記載された目標値であり、この候補の実行環境で確認した結果ではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、(1)題材・ブランド表記・尺・スタイル数・終了CTAを決める、(2)全セグメントの編集表をJSONまたはMarkdownで作る、(3)Node.js、Playwright/Chromium、FFmpeg、numpy/scipy、フォントを準備する、(4)静的サーバーと共通処理・セグメント・カード・レンダー・結合・音声テンプレートを用意する、(5)セグメントを一つずつ実装し、静止画とコンタクトシートを確認してから全体をレンダリングし、ffprobeでフレーム数を確認する、(6)オープニング、カード、フラッシュ、エンディングを制作する、(7)編集表と同じタイミング定数で音楽を作る、(8)動画を結合・エンコードし、コンタクトシート、スペクトログラム、人手でQAする、という流れです。READMEは各セグメントについて `design -> write HTML -> stills -> contact sheet -> full render -> ffprobe frames` の反復も示しています。

## 変更履歴

- 2026-12-21: 初回登録
