---
name: "Winky"
genre: "image-gen"
url: "https://github.com/zyromay/Winky"
repo: "zyromay/Winky"
license: "MIT"
stars: 52
language: "C#"
created: "2026-12-06"
updated: "2026-12-27"
forks: 3
open_issues: 1
commits_30d: 51
commit_cadence: "daily"
commits_90d: 51
size_kb: 217645
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度・画質や機能は作者の説明であり、独立した実機検証は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/mapte_fireball/status/2137362831926611990"]
fetched_at: "2026-12-28T06:29:45.277833+00:00"
---

# Winky

## 出来ること

- Windows向けの画像・動画ユーティリティ。画像の圧縮、形式変換、背景除去、2倍/4倍拡大、リンクからの動画・音声保存を提供するとREADMEに記載。拡大はWinkyUpscaler 2のFast/Detailedモデルを使い、GPUまたはCPUで動作すると説明されている。

## 目的・背景

- キーボードショートカットから圧縮、変換、拡大、背景除去、リンク保存をまとめて利用することを目的とする。ファイル処理とAIモデルはPC上に留まるとREADMEに記載されている。

## 依存関係

- 動画処理、WebP/AVIF、圧縮PNGにはFFmpeg、リンク保存にはyt-dlpが必要。セットアップから公式ビルドをSHA-256検証付きで導入できるとREADMEに記載。

## 実行条件

- Windows 10または11の64-bit。セットアップには.NETが含まれる。AI機能の高速化にはDirectX 12対応GPUが必要で、CPUへ自動フォールバックするとREADMEに記載。ソースからビルドする場合はWindows x64と.NET 9 SDKが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式Releasesから `Winky-Setup-<version>.exe` を取得し、実行前にリリースのチェックサムと照合する。インストール後、ショートカットを使って機能を開く。セットアップはユーザー単位でインストールし、管理者権限は不要とREADMEに記載。

## 変更履歴

- 2026-12-28: 初回登録
