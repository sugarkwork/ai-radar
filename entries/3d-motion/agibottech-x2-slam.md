---
name: "AgiBot X2 SLAM"
genre: "3d-motion"
url: "https://github.com/AgibotTech/X2-SLAM"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿がプロジェクト群に挙げる自律ナビゲーションと障害物回避を、このリポジトリの機能として扱う説明は、READMEが明示する役割の限定と食い違う。READMEでは下流のナビゲーション系との連携を説明している。 ナビゲーションの安全性、自己位置推定精度、地図品質は保証されない。元投稿はプロジェクト群について自律ナビゲーションと障害物回避を挙げているが、本モジュールの役割は地図作成と自己位置推定に限定される。ライセンス審査は未完了で、一部の依存物には確認事項が残る。 GitHub APIでライセンスを確認できていません。"
repo: "AgibotTech/X2-SLAM"
stars: 2
forks: 1
open_issues: 0
size_kb: 20508
language: "C++"
created: "2026-12-17"
updated: "2026-12-22"
archived: false
license: "unknown"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2134126442246201434"]
fetched_at: "2026-12-22T14:37:45.389951+00:00"
---

# AgiBot X2 SLAM

## 出来ること

- READMEによると、RTAB-Mapでステレオ画像とLiDARを利用し、DB、2D占有格子、PCDを出力する。同一地図を用いたコールドスタートの自己位置推定と、PCD / 3D-BBSによる大域的な再位置推定を提供する。経路計画や障害物回避は本モジュールの提供機能として示されておらず、下流のナビゲーション系と連携する。

## 目的・背景

- 既存のSLAM技術をAgiBot X2のセンサーに適合させた参照実装。map → body_zup のTFと地図ファイルを出力し、閉源PnCなどのナビゲーション系と連携できる。

## 依存関係

- Ubuntu 22.04、ROS 2 Humble、CUDA、Rootless Podman、NVIDIA CDI、デバイスGIDマッピングを使用する。RTAB-Map、rtabmap_ros、Livox-SDK2、vision_opencvはビルド時に取得される。第三者コンポーネントはそれぞれのライセンスに従う。

## 実行条件

- 対象はAgiBot X2 PC2（Jetson Orin NX、ARM64）、アカウントはagi。AimDK 1.2を基準とし、ファームウェアとSDKの版を合わせる。原著コードと文書はMulan PSL v2。第三者依存物のライセンスは個別確認が必要。自己位置推定時には腰部が動く場合がある。現地操作者が周囲の安全、遠隔操作との競合がないこと、ハードウェア非常停止へのアクセスを確認し、隔離環境で受入試験を行う。非常時はハードウェア非常停止を使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式X2サイトから対応SDKを取得し、/home/agi/aimdk に配置して src/aimdk_msgs を確認する。ARM64の agi/aimdk-dev:dev イメージを事前にインポートする。リポジトリを /home/agi 配下の非隠しディレクトリに置き、docs/en/getting-started.md の環境構築とビルド手順を参照する。実機使用前に安全条件を確認し、競合するネイティブのslamのみ停止して他の必要なプロセスを維持する。起動方法は docs/en/usage-examples.md を参照する。

## 変更履歴

- 2026-12-22: 初回登録
