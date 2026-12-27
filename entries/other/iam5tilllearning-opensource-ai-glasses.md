---
name: "OpenSource-Ai-Glasses"
genre: "other"
url: "https://github.com/Iam5tillLearning/OpenSource-Ai-Glasses"
repo: "Iam5tillLearning/OpenSource-Ai-Glasses"
license: "Apache-2.0"
stars: 511
language: "C"
created: "2025-09-09"
updated: "2026-12-19"
forks: 90
open_issues: 2
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 5
size_kb: 344317
archived: false
flags: ["unverified"]
risk_notes: "READMEは文書の完成度を45%とし、開発初期段階と説明している。投稿文の「左テンプルのボタンを押してAIに話しかける」操作手順は、提示されたREADME範囲では確認できない。公式キットのv0.6.x/v0.7.xファームウェアは2026-01-01以降に製造された統合ハードウェア向けと記載されている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2124503174795198740"]
fetched_at: "2026-12-27T02:42:41.038529+00:00"
---

# OpenSource-Ai-Glasses

## 出来ること

- 組み込みLinuxベースのスマートグラス向けシステムソフトウェアとアプリケーションスタックを開発できる。READMEはRV1106Bベースの任意の開発ボードを出発点にできるとし、カメラ映像のRTSP配信、Androidクライアントによる接続・管理・デバッグ、BLEテキスト通信、録音制御やディスプレイ送信などのSDK機能を挙げる。単眼ディスプレイはオプション。

## 目的・背景

- 医療、産業、教育、一般消費者向けの用途を想定したオープンソースのスマートグラスプラットフォーム。オープンソースの主な対象はシステムソフトウェアとアプリケーションスタックで、独自のRV1106B開発ボードでも開発可能とREADMEに記載されている。

## 依存関係

- 提示されたREADME範囲では、開発環境としてUbuntu/DebianまたはWindows上のWSL2で動くUbuntu/Debianを推奨し、ビルド依存関係のセットアップスクリプトを案内している。具体的な依存パッケージ一覧は確認できない。

## 実行条件

- README記載の現行v0.7.0ファームウェアは、2026年1月1日以降に製造された統合ハードウェアと互換。独自開発の場合はRV1106Bベースの開発ボードを使い、周辺機器の適合作業が必要。開発ホストはUbuntu/DebianまたはWSL2上のUbuntu/Debianを推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、開発環境の取得元として`https://github.com/makevary/AIGLASS_DEV_ENV`を案内し、`git clone https://github.com/makevary/AIGLASS_DEV_ENV.git`、`cd AIGLASS_DEV_ENV`、`./setup_build_env`の順でセットアップを始める。

## 変更履歴

- 2026-12-27: 初回登録
