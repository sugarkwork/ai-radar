---
name: "魔因漫创 Moyin Creator"
genre: "video-gen"
url: "https://github.com/MemeCalculate/moyin-creator"
repo: "MemeCalculate/moyin-creator"
license: "AGPL-3.0"
stars: 4888
language: "TypeScript"
created: "2026-02-09"
updated: "2026-11-26"
forks: 977
open_issues: 34
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 13614
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Chenfacai0/status/2126369461292687436"]
fetched_at: "2026-11-29T01:38:46.145738+00:00"
---

# 魔因漫创 Moyin Creator

## 出来ること

- READMEによると、脚本をシーン・分鏡・台詞へ分解し、角色・场景の作成、分镜作成、画像・動画生成へつなぐデスクトップ制作ツールです。複数のAI画像・動画サービスに対応し、APIキーのローテーション、並列タスク、失敗時の再試行を説明しています。Seedance 2.0については、画像・動画・音声参照を使った複数ショットの動画生成と入力制約の自動検証を掲げています。これらはREADME記載の機能説明で、独立した動作確認ではありません。

## 目的・背景

- READMEは、短編ドラマ、アニメ番組、予告編などの制作工程を、脚本から完成映像まで一括して扱い、反復・大量制作に使うツールとして紹介しています。

## 依存関係

- README記載の構成はElectron 30、React 18、TypeScript、electron-vite（Vite 5）、Zustand 5、Radix UI、Tailwind CSS 4、`@opencut/ai-core`です。実行時には利用するAIサービスのAPIキーを設定します。

## 実行条件

- READMEの環境要件はNode.js 18以上、npm 9以上です。起動手順はリポジトリをcloneし、`npm install`、`npm run dev`を実行します。起動後、「設定 → API 配置」でAIサービスのAPIキーを入力します。READMEはWindowsインストーラーのビルド手順も記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`git clone https://github.com/MemeCalculate/moyin-creator.git`、`cd moyin-creator`、`npm install`、`npm run dev`です。起動後に設定画面で利用するAIサービスのAPIキーを登録します。

## 変更履歴

- 2026-12-04: 初回登録
