---
name: "墨观 Inkstone"
genre: "other"
url: "https://github.com/Konata9/inkstone"
repo: "Konata9/inkstone"
license: "MIT"
stars: 293
language: "TypeScript"
created: "2026-10-21"
updated: "2026-11-16"
forks: 18
open_issues: 3
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 67
size_kb: 6367
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/bkdgiffug/status/2120790953128497539"]
fetched_at: "2026-12-06T02:50:07.690268+00:00"
---

# 墨观 Inkstone

## 出来ること

- READMEによると、526種の中国伝統色をもとにした6種類のコードテーマを提供する。VS Code系エディター、Zed、Ghostty、Kaku / WezTerm、OpenCode、DeepSeek Harness（DSH）に対応すると記載されている。

## 目的・背景

- 作者は、同じ色相構成を保ちながら明暗や彩度を変えたテーマを設計し、編集画面の色分けに中国伝統色を取り入れることを意図している。コントラストや彩度の制約をビルド時に検査するとREADMEに記載されている。

## 依存関係

- READMEの導入手順ではpnpmを使用する。依存パッケージの内訳は添付READMEに記載がない。

## 実行条件

- VS Code系エディターはMarketplace、Open VSX、またはVSIXから導入できる。Ghostty、Kaku / WezTerm、OpenCode、Zed、DSH向けはリポジトリを取得し、pnpm install後に対象ごとのインストールスクリプトを実行する手順が記載されている。Kaku 0.27.1以降はTOML、旧版Kaku / WezTermはLuaを使うとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- VS Code系ではMarketplaceまたはOpen VSXから「Konata9.inkstone」をインストールし、コマンドパレットで「Preferences: Color Theme」を実行して6種類のいずれかを選ぶ。その他の対応先はリポジトリで `pnpm install` を実行後、例としてGhosttyなら `pnpm install:ghostty`、OpenCodeなら `pnpm install:opencode` を実行する。

## 変更履歴

- 2026-12-06: 初回登録
