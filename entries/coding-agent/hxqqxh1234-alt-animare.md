---
name: "ANIMARE"
genre: "coding-agent"
url: "https://github.com/hxqqxh1234-alt/ANIMARE"
repo: "hxqqxh1234-alt/ANIMARE"
license: "unknown"
language: "Python"
flags: ["unverified"]
risk_notes: "作者は、未経験者が別の環境で未知の絵を使って全工程を再現できるか未検証と記載。PSD2Liveと任意のネイティブレンダラーは別途インストールが必要だが、READMEだけでは対応版・詳細な環境要件を確認できない。オープンソースライセンスは付与されていないとREADMEに記載。 GitHub APIでライセンスを確認できていません。"
stars: 3
forks: 0
open_issues: 0
size_kb: 7552
created: "2026-12-20"
updated: "2026-12-22"
archived: false
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2137398136519663854"]
fetched_at: "2026-12-28T10:58:29.954499+00:00"
---

# ANIMARE

## 出来ること

- READMEによると、1枚のイラストからLive2D用ポートレートを作る会話型ワークフロー。コーディングエージェントが絵をパーツに分け、隠れる領域を補い、その絵に合わせたリグを作成する。改訂ごとの入力を保持し、メッシュと遮蔽を確認して、外部エディターを操作し`.psd2live`プロジェクト、`.cmo3`ファイル、VTube Studio用パッケージを出力すると説明されている。

## 目的・背景

- リギング経験のない人が、VTube Studioで使うキャラクターを作成・修正できるようにすることを目指す実験的プロジェクト。READMEでは、結果は別々のキャラクターとローカルの試作で得られたものと説明している。

## 依存関係

- READMEはPSD2Liveと任意のネイティブレンダラーを別途インストールすると案内している。具体的な対応版や全依存関係は、提供されたREADME本文では確認できない。

## 実行条件

- READMEに記載されたリポジトリ内のデモ実行例は`python -B -m inspection.demo`、`python -B -m dialogue.demo`、`node controls/demo.mjs`、`python -B beacon.py private/beacon`。Studioのクリップビューアーとターンラボはオフライン動作すると説明されている。フルワークフローのOSや環境要件はREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを展開し、セットアップガイドに従ってコーディング環境を用意し、プロジェクトスキルを使って`$animare`を呼び出す。既存ビルドの改訂では、READMEが案内するrevision手順に従い、基準版を保持して編集範囲を限定し、保護領域を確認して取り消し・やり直しを行う。PSD2Liveと任意のネイティブレンダラーは別途インストールが必要。

## 変更履歴

- 2026-12-28: 初回登録
