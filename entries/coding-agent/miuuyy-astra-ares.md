---
name: "Astra-Ares"
genre: "coding-agent"
url: "https://github.com/miuuyy/Astra-Ares"
repo: "miuuyy/Astra-Ares"
license: "MIT"
stars: 315
language: "JavaScript"
created: "2026-09-22"
updated: "2026-11-12"
forks: 27
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 13
size_kb: 761
archived: false
flags: ["unverified"]
risk_notes: "実験的な参照実装で、別途パッチ適用したCodex CLIをビルドして使う必要がある。READMEは日常開発向けの完成度ではないと説明している。README掲載の検証情報は提供された抜粋に含まれず、実用性・再現性は未確認。作者の機能・効果の説明は独立した実測ではない。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/GitTrend0x/status/2121596592134160816"]
fetched_at: "2026-12-15T15:34:47.249210+00:00"
---

# Astra-Ares

## 出来ること

- READMEによると、Codexタスク実行中にJevがタスク文脈を読み、GPT-6 Astra、Sol、Lunaの次の生成に使う推論 effort と、その設定を維持する生成数を選ぶ。選択モデルは固定され、Codexが設定を反映する。作者は、次の処理に合わせて推論の深さを調整しトークン使用量を減らすことを目的としていると説明している。Jevの判断はOpenRouter等の選択したプロバイダーへ送られ、選択モデルはCodexからOpenAIへ直接接続する。

## 目的・背景

- 適応型の推論 effort 選択をエージェントシステムへ取り入れるための実験的な参照実装。READMEは、日常開発向けの完成済みアプリというより実験・統合向けとしている。

## 依存関係

- Node.js 22以上、npm、Git、curl、tar、ネイティブC/C++ビルドツールチェーン、rustup経由のRustが必要。初回ビルドに約10 GBの空き容量と数分を見込む。ビルド時に上流が固定したRustツールチェーンを導入する。

## 実行条件

- macOS、Linux、Windows向けのビルド手順がある。WindowsではrustupのMSVCツールチェーン、Visual Studio Build ToolsのC++ workloadとWindows SDK、PATH上のgit・curl・tarが必要。Jev用にはOpenRouter APIキーとチャージ済みクレジットが必要。選択モデル用には対象モデルを利用できる既存のCodexログインが別途必要。Windows以外では通常のCodex CLIとは別のパッチ済みCLIをソースからビルドする。macOSのCodexデスクトップアプリ利用には追加設定が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のmacOS/Linux手順: `git clone https://github.com/miuuyy/Astra-Ares.git`、`cd Astra-Ares`、`npm ci`、`npm run setup`、`npm link`。続いてOpenRouter APIキーを用意し、`ares configure`で登録する。`astra-ares`を起動し、Codexの`/model`からAstra Ares、Sol Ares、Luna Aresを選択する。WindowsはREADMEが案内するPowerShell用インストール手順を使う。

## 変更履歴

- 2026-12-15: 初回登録
