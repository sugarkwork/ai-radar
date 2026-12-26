---
name: "Figma to Code"
genre: "coding-agent"
url: "https://github.com/bernaferrari/FigmaToCode"
repo: "bernaferrari/FigmaToCode"
license: "GPL-3.0"
stars: 5335
language: "TypeScript"
created: "2020-06-19"
updated: "2026-12-16"
forks: 511
open_issues: 55
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 18
size_kb: 17249
archived: false
flags: ["unverified"]
risk_notes: "READMEはプラグインの変換機能を説明していますが、各出力の実用性や再現性は独立検証されていません。READMEではCLIの実行条件としてNode 24とpnpm 11が示されています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xclayo/status/2132607885041426920"]
fetched_at: "2026-12-26T17:59:36.718439+00:00"
---

# Figma to Code

## 出来ること

- Figmaのframe、component、group、layerから、HTML、React（JSX）、Svelte、styled-components、Tailwind CSS、Flutter、SwiftUI、Jetpack Compose向けのコードを生成する。コードのコピーや、コードと画像素材を含むスタータープロジェクトのダウンロードに対応。READMEによると、変換はFigma内で行われ、デザインを別サービスへアップロードしない。

## 目的・背景

- Figmaのレイヤー構造や外観を、既存アプリに取り込めるコードへ変換する。READMEは、生成結果を対象プラットフォームで確認し、動作・アクセシビリティ・データ連携を開発者が補うよう案内している。既存リポジトリの読み込みや既存コンポーネントへの自動マッピング、編集内容の同期は行わないと説明されている。

## 依存関係

- リポジトリからのCLI実行例はNode 24とpnpm 11を使用する。README記載の追加条件は、Flutter出力がFlutter 3.47以降、SwiftUI出力がiOS 16以降、Compose出力がJDK 17とAndroid SDK 37.2。

## 実行条件

- 基本利用はFigma Designプラグインでレイヤーを選択して出力形式を指定する。Dev Modeではコード生成パネルから出力できる。オフラインのローカルJSON変換は、Figmaで「About → Copy Selection JSON」を使ってJSONを保存し、リポジトリのCLIを実行する。READMEの例は `pnpm install`、coreのbuild、`node packages/cli/src/cli.js convert ... --target react-tailwind --json`。Figmaリンク経由ではFigmaへのアクセスが必要。HTTP API利用時は選択内容を選んだサーバーへ送信する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Figma to Codeプラグインをインストールし、小さなAuto Layout frameを選ぶ。2. Figma Designでプラグインを起動し、TailwindとReact（JSX）を選択する。3. プレビューと変換警告を確認し、コードをコピーするか「Download project → Vite」を選ぶ。READMEは、生成コードの見た目や挙動を実際の対象環境でも確認するよう案内している。

## 変更履歴

- 2026-12-26: 初回登録
