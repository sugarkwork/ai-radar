---
name: "Animate UI"
genre: "3d-motion"
url: "https://github.com/imskyleen/animate-ui"
license: "unknown"
repo: "imskyleen/animate-ui"
stars: 5443
forks: 318
open_issues: 1
size_kb: 126815
language: "TypeScript"
created: "2025-03-26"
updated: "2026-12-16"
archived: false
commits_30d: 8
commits_90d: 100
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2134542691224727647"]
fetched_at: "2026-12-21T07:52:31.925576+00:00"
---

# Animate UI

## 出来ること

- Motionを利用したアニメーション付きプリミティブをRadix UI、Base UI、React Aria向けに提供する。READMEではshadcn/uiのコンポーネントを維持しながらimportを差し替える方法を紹介している。

## 目的・背景

- 既存のUIコンポーネントにアニメーションを導入するためのライブラリ。作者はプリミティブの差し替えによる導入を案内している。

## 依存関係

- READMEではMotionを使用し、Radix UI、Base UI、React Aria向けのプリミティブを提供すると説明している。依存パッケージのバージョンは記載されていない。

## 実行条件

- CLIの導入例は既にshadcn/uiコンポーネントがインストールされた環境を対象とする。OSやNode.jsの必要バージョンはREADMEに記載されていない。ライセンスはMIT with Commons Clauseで、READMEではコンポーネント自体の販売・再配布を制限している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEでは既存のshadcn/uiコンポーネントをまとめてアニメーション化するコマンドとして `npx @animate-ui/cli@latest animate all` を案内している。手動の場合、Accordionのimportを `radix-ui` から `@animate-ui/react/primitives/radix-ui` に変更する。

## 変更履歴

- 2026-12-22: 初回登録
