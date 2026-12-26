---
name: "PRISM H3 控制台"
genre: "video-gen"
url: "https://github.com/Mengedameng/PRISM-H3"
repo: "Mengedameng/PRISM-H3"
license: "MIT"
stars: 0
language: "PowerShell"
created: "2026-12-24"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 33501
archived: false
flags: ["unverified"]
risk_notes: "READMEは配布者による説明で、記載された動作や性能を独立に確認したものではありません。配布物の取得先にはGitHub Releasesと百度网盘が案内されていますが、同梱されるモデル・実行時コンポーネントの個別ライセンス条件はREADMEだけでは確認できません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ren_ai_coach/status/2136791017894314314"]
fetched_at: "2026-12-26T14:46:18.640891+00:00"
---

# PRISM H3 控制台

## 出来ること

- READMEでは、ComfyUI H3バックエンドに接続するWindowsデスクトップクライアントとして説明されています。文生動画、首帧、首尾帧、全能参考图の4モード、キュー・履歴管理、生成後のRTX動画超解像、複数結果の同期比較などを案内しています。

## 目的・背景

- 配布者の説明では、配套ComfyUI H3の操作・管理を行うクライアントです。クライアントはモデル、ワークフロー、自定义节点を変更せず、生成失敗時に自動再試行しないと記載されています。

## 依存関係

- 動画生成にはComfyUI H3、対応ノード、Python依存関係、モデルの別途設定が必要とREADMEにあります。開発にはWindows上のNode.js 22.13以降が必要です。

## 実行条件

- README記載のデスクトップ要件はWindows 10/11 64-bit、NVIDIA GPU、NVIDIA R580以降、CUDA 13.0、PyTorch 2.13+cu130、RAM 32GB以上です。推奨はVRAM 12GB以上、最低構成として8GB軽量版を記載。インストール先は英数字のパス、非システムNTFSドライブに95GB以上（軽量版60GB以上）としています。これらは配布者の記述で、独立確認はしていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、GitHub Releasesからセットアップ版またはポータブル版を取得して起動し、上部の「启动后端」を押してComfyUI H3に接続します。毎回起動したい場合は「连接设置」で自動起動を設定し、終了時は「安全关闭」を選びます。使用するバックエンドによっては接続設定で起動プログラムやアドレスの指定が必要です。

## 変更履歴

- 2026-12-26: 初回登録
