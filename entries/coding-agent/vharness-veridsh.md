---
name: "veriDSH"
genre: "coding-agent"
url: "https://github.com/vharness/veriDSH"
flags: ["unverified"]
risk_notes: "DeepSeek Harnessとの100%互換性は作者の主張。形式検証はRust製マイクロカーネルの制御ロジックが対象で、ホスト・ネイティブプラグイン・OSの動作に依存する。"
repo: "vharness/veriDSH"
stars: 281
forks: 2
open_issues: 1
size_kb: 527700
language: "TypeScript"
created: "2026-12-17"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2135636784516149393"]
fetched_at: "2026-12-23T21:59:32.800719+00:00"
---

# veriDSH

## 出来ること

- ツール呼び出しと結果の対応維持、承認引数に結び付いた単回許可、依存関係の循環検出とリソースのクリーンアップ管理を行うとREADMEは説明する。Web UIとヘッドレス実行を備える。

## 目的・背景

- エージェントの中断後に古い承認が戻る場合など、未完了処理の扱いをマイクロカーネルで制御する。Verusによる制御ロジックの検証と、埋め込みカーネルのSHA-256照合を区別する。

## 依存関係

- ソースビルドにはNode.js 24.22.3、pnpm、ネイティブビルドツールが必要。利用時はDeepSeek APIキーまたは別プロバイダーの設定を案内している。

## 実行条件

- READMEはmacOS向けRC.4インストーラーとLinux x64配布物を案内する。macOSでは書き込み可能で既存のveriDSH-rc4ディレクトリがない場所を使用する。信頼できるワークスペースを選択し、権限付与前にSAFETY.mdを確認する。Windowsの手順は添付READMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux x64ではReleasesからアーカイブを取得・展開し、veriDSHディレクトリで `./bin/vdsh --vh-verify`、続いて `./bin/vdsh web` を実行する。端末に表示されたログインリンクは非公開にし、Settings → Modelsでプロバイダーを設定する。ソースからは `git clone --branch veriDSH https://github.com/vharness/veriDSH.git`、`cd veriDSH`、`pnpm install --frozen-lockfile`、`pnpm build`、`pnpm vdsh --vh-status`、`pnpm vdsh web` の順に実行する。

## 変更履歴

- 2026-12-23: 初回登録
