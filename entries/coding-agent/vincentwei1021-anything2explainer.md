---
name: "anything2explainer"
genre: "coding-agent"
url: "https://github.com/Vincentwei1021/anything2explainer"
repo: "Vincentwei1021/anything2explainer"
license: "unknown"
stars: 3494
language: "TypeScript"
created: "2026-09-08"
updated: "2026-11-21"
forks: 439
open_issues: 4
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 47
size_kb: 15841
archived: false
flags: ["unverified"]
risk_notes: "READMEが対応言語として示すのは中国語と英語です。日本語対応は確認できません。Windowsでのフルレンダリングも未検証と記載されています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/lumenxbt/status/2123898750494019842"]
fetched_at: "2026-11-22T14:28:49.429809+00:00"
---

# anything2explainer

> 出典の確認日時: 2026-11-22 14:28 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Claude Code / Codex向けスキルとして、トピックや記事・文書からナレーション付き解説動画を作る方法とRemotionテンプレートを提供します。README記載の出力仕様は1280×720、30fps、H.264のMP4で、音声、字幕、章カード、進捗バーなどを含みます。調査資料、ナレーション、絵コンテ、ショット別コード、品質確認資料も生成対象です。

## 目的・背景

- 動画フレームをRemotion（React + TypeScript）のコードで描画する解説動画制作手法です。READMEはストック映像や生成動画モデルを使わず、フレームをコードで描く方式と説明しています。

## 依存関係

- README記載の基本要件はNode.js 18以上、ffmpeg、Python 3、edge-tts、numpy、Pillow、SciPyです。英語ナレーションで既定のkokoro-82mを使う場合はkokoro、soundfile、espeak-ngも必要です。Linux / ARMではChromiumの指定や別のTTSエンジンを使う手順も記載されています。

## 実行条件

- Claude CodeまたはCodexに作りたい動画を依頼して利用します。READMEでは制作工程を9段階とし、利用者への確認は4つのチェックポイントで行うと説明しています。開発環境はmacOSで、スクリプト単体テストはLinuxでも通過したとの記載があります。WindowsはGit Bash、Python 3、Node.js、ffmpegが必要で、フルレンダリングは未検証です。

対応言語: 動画のナレーション・字幕等に中国語または英語を指定可能。READMEは入力言語の自由度や他言語の対応を明記していない。TTSエンジンや設定で音声経路が異なる。（出典: https://github.com/Vincentwei1021/anything2explainer）
日本語対応: READMEが動画言語として示すのは中国語または英語で、日本語対応の記載はない。日本語の対応可否は確認できない。（出典: https://github.com/Vincentwei1021/anything2explainer）

## 最短手順

- リポジトリをcloneし、ディレクトリをClaude CodeまたはCodexのスキルフォルダにシンボリックリンクします。依存ツールをREADMEのInstall手順に沿って導入し、Claude Code / Codexで作りたい解説動画を依頼します。

## 変更履歴

- 2026-12-05: 初回登録
