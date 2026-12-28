---
name: "Blender Scene Agent"
genre: "agent-framework"
url: "https://github.com/davrous/blenderagent"
flags: ["unverified"]
risk_notes: "GitHub API上のライセンス情報はunknown。READMEの提示範囲ではライセンス条件を確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "davrous/blenderagent"
stars: 10
forks: 4
open_issues: 0
size_kb: 5750
language: "Python"
created: "2026-02-26"
updated: "2026-11-12"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 9
commit_cadence: "monthly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130920459306991813"]
fetched_at: "2026-12-28T03:54:20.661166+00:00"
---

# Blender Scene Agent

## 出来ること

- テキストや画像・動画の参照からBlenderシーンを作成し、基本形状やマテリアルを追加できる。Microsoftの3Dモデルサービスを検索してGLBを読み込み、Poly HavenのPBRテクスチャを検索してオブジェクトに適用する機能、ビューポート画像の取得、EEVEEまたはCyclesでのレンダリング、.blend/.glbの出力、カメラアニメーション動画の作成がREADMEに記載されている。Webchat、Teams、任意のAzure Speech音声入出力に対応するとREADMEは説明している。

## 目的・背景

- Docker内のヘッドレスBlenderを操作し、チャットでシーンを組み立てて確認・レンダリング・出力するAIエージェント。READMEではMicrosoft Agent FrameworkとAzure AI Foundryを利用し、BlenderとはBlenderMCPのTCPソケットプロトコルで通信すると説明している。

## 依存関係

- README記載の前提はDocker、デプロイ済みモデルを持つAzure AI Foundryプロジェクト、Azure認証情報。画像参照解析には画像入力と構造化出力をサポートするモデルが必要。Blob Storageへの成果物保存には、実行主体へのStorage Blob Data ContributorおよびStorage Blob Delegatorロール付与が必要とされる。

## 実行条件

- READMEのローカル環境向け手順では、Azure Blob Storageアカウントと非公開のscreenshotsコンテナを用意し、Azure CLIで認証したうえで必要なBlobロールを付与する。READMEにはAzure環境のセットアップ、ビルド・実行、Webchat/Teams/音声の利用手順への案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのReading Pathに従い、Prerequisitesを確認し、Setup for your own Azure environmentの手順でBlob Storageと権限を設定してからBuild & Runへ進む。起動後はWebchatまたはTeamsから形状作成や素材検索を依頼し、結果を確認してレンダリングまたは.blend/.glb出力を行う。

## 変更履歴

- 2026-12-28: 初回登録
