---
name: "showtime"
genre: "video-gen"
url: "https://github.com/FavioVazquez/showtime"
repo: "FavioVazquez/showtime"
license: "MIT"
stars: 360
language: "Python"
created: "2026-09-28"
updated: "2026-10-17"
forks: 35
open_issues: 22
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 86
size_kb: 33244
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/RealMarvelX/status/2134592395190636639"]
fetched_at: "2026-12-21T03:09:46.282851+00:00"
---

# showtime

## 出来ること

- 公式READMEでは、コーディングエージェントに指示して、モーショングラフィックス、ナレーション、音楽、効果音、字幕、映像編集、プラットフォーム向け書き出しを行うローカル動画制作ツールと説明されています。クラウドAIサービスやAPIキーを使わず、アップロードなしで動作するとREADMEは述べています。

## 目的・背景

- READMEは、コーディングエージェントに動画制作の指示を出し、利用者のマシン上でレンダリングするローカルスタジオとして紹介しています。

## 依存関係

- Quick startでは、前提としてuvとNode.jsをインストールするよう案内しています。READMEの記載ではNode.js 24または22 LTSを推奨し、20以上が動作します。

## 実行条件

- READMEにはIntel Mac、Apple Silicon、Linux x64、Linux arm64、Windows x64、Windows 11 on Armでのテスト表示があります。Windows 10/11 desktopは未実施と記載されています。初回セットアップでは追加ダウンロードがあり、READMEは通常2〜6分と案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. uvとNode.jsをインストールし、コーディングエージェントを再起動します。2. 対応エージェント向けの手順に従ってshowtimeを追加します。READMEのClaude Code例は `/plugin marketplace add FavioVazquez/showtime`、続けて `/plugin install showtime@showtime` です。Agent Skills対応エージェントでは `npx skills add FavioVazquez/showtime` も案内されています。3. エージェントに動画制作を依頼します。初回は不足物の確認とセットアップが案内され、READMEではセットアップを利用者が許可した後に実行すると説明されています。

## 変更履歴

- 2026-12-21: 初回登録
