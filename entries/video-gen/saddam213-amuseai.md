---
name: "AmuseAI"
genre: "video-gen"
url: "https://github.com/saddam213/AmuseAI"
repo: "saddam213/AmuseAI"
stars: 808
forks: 122
open_issues: 0
size_kb: 114883
language: "C#"
created: "2025-12-09"
updated: "2026-12-19"
archived: false
license: "Apache-2.0"
commits_30d: 36
commits_90d: 66
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/PeterZhaooo/status/2134770821206102085"]
fetched_at: "2026-12-21T00:17:55.659222+00:00"
---

# AmuseAI

## 出来ること

- READMEによると、Windows上で画像・動画・音楽・音声・テキストを生成できる。Image to Videoで画像から動画を生成し、Video Composeで生成クリップとローカル素材を編集できる。

## 目的・背景

- 作者は、素材の生成と編集をPC内で行い、アカウントやサブスクリプションを不要にする設計を説明している。

## 依存関係

- 画像・動画にはStableDiffusion.cpp、音声にはAudio.cpp、言語モデルにはLlama.cppなどを使用。初回起動時にハードウェアに合うバックエンドを取得する。Python環境の手動インストールは不要とされる。

## 実行条件

- Windows 10 1809以降の64bit、Vulkan対応GPU、空き容量20GBが最低要件。小規模画像モデル向けにVRAM 8GB、動画や大型モデル向けに16GB以上を記載。実際の互換性はGPU・ドライバー・バックエンドに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesの最新版からインストーラーを取得する。2. インストール後、スタートメニューからAmuseを起動する。3. モデル保存先を選びInstallを押す。4. Modelsから動画用モデルを取得する。5. Image to Videoで写真からクリップを生成する。6. Video Composeに生成クリップとローカル素材を配置して接続を確認する。

## 変更履歴

- 2026-12-21: 初回登録
