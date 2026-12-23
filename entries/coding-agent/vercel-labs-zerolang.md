---
name: "zerolang"
genre: "coding-agent"
url: "https://github.com/vercel-labs/zerolang"
repo: "vercel-labs/zerolang"
stars: 6014
forks: 376
open_issues: 18
size_kb: 83621
language: "TypeScript"
created: "2026-05-15"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/nagi_aiwatch/status/2133942452495233290"]
fetched_at: "2026-12-23T09:59:15.354095+00:00"
---

# zerolang

## 出来ること

- エージェント向けに、x86-64、AArch64、WebAssemblyの機械語を16進バイト列で直接編集・検証するCLI。バイト範囲の観察、書き込み、テスト、トレース、ファジング、変更履歴の確認を提供する。WebAssemblyは検証・実行に対応するが、プロジェクト作成・編集コマンドのwasmターゲットは未対応。

## 目的・背景

- 作者は実行バイナリを唯一のプログラム成果物とし、意図・テスト・検証履歴を関連付ける設計を説明している。命令のアセンブルや自動書き換えは行わない。実用性・再現性は未確認（unverified）。

## 依存関係

- ソースビルドにはNode.js、pnpm、clang、lldが必要。差分テストにはlibzydis-devが必要。Linux x86_64のネイティブ実行にはzeroと同じ場所にguest-execを配置する。

## 実行条件

- 配布バイナリはLinux x64/arm64（musl版あり）、macOS arm64/x64、Windows x64。対象プログラムのネイティブ形式はLinux用静的PIE ELF64。AArch64には内蔵エミュレーター、WebAssemblyには内蔵インタープリターを使用できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのソースビルド手順。
```sh
git clone https://github.com/vercel-labs/zerolang
cd zerolang
pnpm install
pnpm run build
install -m 0755 dist/zero ~/.local/bin/zero
```
Linuxでは `dist/guest-exec` も同じディレクトリに配置する。導入後の例は `zero new demo`、`zero observe --project demo --range leaf_main`。README記載の書き込み例を適用した後、`zero verify --project demo`、`zero test --project demo`、`zero receipt --project demo` で確認する。

## 変更履歴

- 2026-12-23: 初回登録
