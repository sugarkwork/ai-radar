---
name: "LibreCorsa"
genre: "3d-motion"
url: "https://github.com/librecorsa/librecorsa"
repo: "librecorsa/librecorsa"
license: "AGPL-3.0"
stars: 509
language: "TypeScript"
created: "2026-10-14"
updated: "2026-12-24"
forks: 138
open_issues: 77
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 493331
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明はリポジトリ作者による記述で、独立した動作検証は未実施。README抜粋が途中で切れているため、実行手順や依存関係の詳細は確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2136028356365762708"]
fetched_at: "2026-12-24T17:30:33.648537+00:00"
---

# LibreCorsa

## 出来ること

- READMEによると、LibreCorsaはブラウザーで動くレーシングシミュレーター。車両物理は500 Hz固定ステップ（2 kHzのサブステップ4回）で計算し、タイヤの熱・摩耗、サスペンション、空力、天候などを扱う。複数の車種と24コース（40レイアウト）、ヒルクライム2コースを収録し、キャリア、タイムトライアル、AIレース、リプレイ、テレメトリー、ピアツーピアのマルチプレイを備えると説明されている。これらはREADME上の説明で、独立した動作確認はしていない。

## 目的・背景

- READMEでは、ブラウザーでインストールなしに遊べるオープンソースのレースシミュレーターとして紹介されている。プロジェクトはF1、FIA、チーム、サーキットとは無関係のファンプロジェクトと明記されている。

## 依存関係

- READMEに記載された技術スタックはNext.js 16、Three.js、WebGL2。オンライン機能には任意のCloudflare Workerを利用すると説明されている。詳細な依存関係はこのREADME抜粋から確認できない。

## 実行条件

- READMEによると、現代的なブラウザーでサイトを開いてプレイできる。デスクトップアプリはWindows x64、macOS（Apple Silicon・Intel）、Linux x64向け、AndroidアプリはAndroid 7以降（Chromeが必要）とされている。ハードウェア要件の詳細はREADME内の性能ガイドへの案内にとどまり、この抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、https://librecorsa.org/ を現代的なブラウザーで開く。デスクトップ・Androidアプリを使う場合は https://librecorsa.org/download またはGitHub Releasesから入手する。

## 変更履歴

- 2026-12-24: 初回登録
