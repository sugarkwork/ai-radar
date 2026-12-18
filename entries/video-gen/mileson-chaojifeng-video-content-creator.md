---
name: "Chaojifeng Video Content Creator"
genre: "video-gen"
url: "https://github.com/mileson/chaojifeng-video-content-creator"
repo: "mileson/chaojifeng-video-content-creator"
license: "MIT"
stars: 120
language: "HTML"
created: "2026-11-12"
updated: "2026-11-12"
forks: 24
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 4319
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/GitTrend0x/status/2121928732235460756"]
fetched_at: "2026-12-18T20:10:53.606233+00:00"
---

# Chaojifeng Video Content Creator

## 出来ること

- 公式READMEによると、Agent Skills対応のコーディングAgentに導入し、企画・調査・台本・絵コンテ・素材監査・音声の文字起こしと整音・字幕・特效粗剪・公開用パッケージ作成を段階的に行うためのSkill。各段階に成果物があり、途中の段階から開始できる。READMEは148個のHTML/GSAP特效を挙げ、字幕のタイムスタンプに合わせた配置やHyperframes用オーバーレイトラックの作成を説明している。Skill自体には動画生成モデル、カバー生成器、公開作業台は含まれず、自動モードも対外公開を行わないと記載されている。これらはREADME記載の機能説明であり、独立した動作確認ではない。

## 目的・背景

- 動画制作の各工程をAgent Skillとしてまとめ、段階ごとの成果物や確認工程を設けて作業を進める構成。READMEは、音声の剪口確認、画面収録内の住所情報のマスキング確認、字幕や映像のリスク自動チェックなどを組み込んでいると説明している。

## 依存関係

- README記載では、Python 3の標準ライブラリを使用し、レンダリングと音声剪口チェックにはFFmpegとffprobeが必要。特效オーバーレイのレンダリングにはNode.js 22以上とHyperframesを使う。クラウド文字起こしは任意で、火山引擎APIキーを環境変数から読み取る。特效プレビューはインターネット経由でjsDelivrからGSAPを読み込む。

## 実行条件

- README記載の導入手順は `npx skills add mileson/chaojifeng-video-content-creator`。手動導入の場合は公式リポジトリをcloneし、Agentのskillsディレクトリに所定のディレクトリ名で配置する。PythonスクリプトはmacOSおよびPython 3.12でテストしたとREADMEに記載。清洗や字幕など一部工程はHyperframesがなくても可能とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Agent Skills対応のコーディングAgentで `npx skills add mileson/chaojifeng-video-content-creator` を実行する。
2. Agentに「用 chaojifeng-video-content-creator 帮我做一条 3 分钟的产品介绍视频：先出选题句和调研清单，再写口播稿和分镜。」のように依頼する。
3. READMEの例では、既存の録音動画を渡して文字起こし・フィラー除去・字幕時間に沿った特效配置を依頼できる。レンダリングや音声チェックにはREADME記載の追加依存関係が必要。手順と成果は未検証。

## 変更履歴

- 2026-12-18: 初回登録
