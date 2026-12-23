---
name: "Semgrep"
genre: "other"
url: "https://github.com/semgrep/semgrep"
repo: "semgrep/semgrep"
license: "LGPL-2.1"
stars: 18448
language: "C"
created: "2019-12-13"
updated: "2026-12-23"
forks: 1256
open_issues: 1026
commits_30d: 75
commit_cadence: "daily"
commits_90d: 100
size_kb: 170932
archived: false
flags: ["unverified"]
risk_notes: "投稿の「無料」「同じバグをどこでも見つける」という表現は範囲が広い。READMEによると、Community Editionは単一関数またはファイル内で解析するため、セキュリティ用途では多くの真陽性を見逃す可能性があり、SAST・SCA・シークレットスキャンにはAppSec Platformを推奨している。投稿の無料という記述がどの製品・プランを指すかはREADMEだけでは確認できない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RoundtableSpace/status/2135740651257921700"]
fetched_at: "2026-12-23T20:31:51.229694+00:00"
---

# Semgrep

## 出来ること

- 公式READMEでは、Semgrepをコードを検索してバグを見つけ、セキュリティ対策やコーディング規約を適用する静的解析ツールと説明している。Semgrep Codeは30以上の言語に対応すると記載されている。Community Editionは単一関数またはファイル内の解析に限られ、セキュリティ用途では多くの真陽性を見逃す可能性があるとの注意もある。

## 目的・背景

- 投稿者は、攻撃者が最初に探すものを検出する5つの無料ツールの一つとしてSemgrepを挙げ、「同じバグをあちこちで見つける」と紹介している。これは投稿者の説明であり、検出範囲や効果を独立に測定した結果ではない。

## 依存関係

- READMEにある導入方法はpipx、uv、Homebrew、Pythonのpip、またはDocker。個別の依存パッケージ要件は、確認したREADME本文からは特定できない。

## 実行条件

- README記載のCLI手順はmacOS、Ubuntu/WSL/Linuxを対象とし、macOSではpipx、uv、Homebrewを案内している。Pythonのpip手順はUbuntu/WSL/Linux/macOS向け。Dockerで試す方法も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCLI例では、まず `pipx install semgrep` または `uv tool install semgrep` でインストールする。アプリのルートディレクトリへ移動して `semgrep ci` を実行すると、ソースコードと依存関係をスキャンする。独自の検索例として `semgrep -e '$X == $X' --lang=py path/to/src` も掲載されている。

## 変更履歴

- 2026-12-23: 初回登録
