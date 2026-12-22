---
name: "free-pi-cli"
genre: "coding-agent"
url: "https://github.com/dennisonbertram/free-pi-cli"
repo: "dennisonbertram/free-pi-cli"
license: "MIT"
stars: 166
language: "TypeScript"
created: "2026-08-17"
updated: "2026-12-21"
forks: 36
open_issues: 34
commits_30d: 98
commit_cadence: "daily"
commits_90d: 100
size_kb: 2725
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿本文はDeepSeek V4.1 Flashを無料で無制限と述べるが、READMEでは無制限提供は期間限定としている。 READMEはDeepSeek V4.1 Flashの無料無制限提供を「期間限定」としている。提供期間や現在の実用性は独立確認していないため、最新条件は公式案内で確認すること。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/OLDPANN/status/2134234831017968094"]
fetched_at: "2026-12-21T23:00:46.037388+00:00"
---

# free-pi-cli

## 出来ること

- READMEによると、Freepiはターミナルで動くAIコーディングエージェントで、作業フォルダ内のファイルを読み書きし、コマンドを実行する。サインインしたCLI利用者にはDeepSeek V4.1 Flashの無料無制限利用（期間限定）を案内し、その他のモデルには日ごとの無料利用枠があるとしている。モデル一覧は変動する。

## 目的・背景

- READMEでは、ターミナル広告と無料枠のセッションデータがホスト型モデルの推論費用を支える仕組みと説明している。無料枠のセッションデータは匿名化がベストエフォートで、モデル改善・学習に使われる可能性があり、ライセンスまたは販売の対象となる可能性もあると記載。秘密情報や共有を許可されていないコードには無料枠を使わないよう案内している。これらはREADMEの説明であり、独立した実測ではない。

## 依存関係

- 利用にはNode.js 22.15以降が必要（Current系列では23.8以降）。README記載の通常コマンドに加え、/reverse-engineer-anythingにはNode.js 22.19以降、24.11以降、または26以降が必要。

## 実行条件

- 初回起動時に利用規約へ同意し、freepi.aiでサインインする。READMEではGitHub、Google、メールでのサインインを案内。無料枠は地域によって制限される場合があり、イラン、キューバ、北朝鮮、シリアでは利用不可と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsのPowerShellでは、作業フォルダへ移動して `npx.cmd -y free-pi-cli@latest` を実行する。macOS/Linuxでは `npx -y free-pi-cli@latest`。初回は規約に同意してサインインし、その後は自然言語で依頼する。READMEは実行確認済みの証明ではなく、手順の一次出典として扱う。

## 変更履歴

- 2026-12-22: 初回登録
