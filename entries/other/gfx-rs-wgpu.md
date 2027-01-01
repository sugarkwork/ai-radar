---
name: "wgpu"
genre: "other"
url: "https://github.com/gfx-rs/wgpu"
repo: "gfx-rs/wgpu"
license: "Apache-2.0"
stars: 18993
language: "Rust"
created: "2018-09-13"
updated: "2027-01-01"
forks: 1870
open_issues: 1623
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 89247
archived: false
flags: ["unverified"]
risk_notes: "元投稿が述べるClaude Opus 5.6連携やプロンプトからの制作機能は、添付READMEでは確認できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/marfinxx/status/2138978667459993845"]
fetched_at: "2027-01-01T21:20:33.643456+00:00"
---

# wgpu

## 出来ること

- クロスプラットフォームの安全なRust製グラフィックスAPI。ネイティブではVulkan、Metal、D3D12、OpenGLを利用し、wasmではWebGL2とWebGPU上で動作する。READMEの対応表ではWindows、Linux/Android、macOS/iOS、Webごとに各APIの対応状況を示している。

## 目的・背景

- WebGPU標準を基礎にしたネイティブRustライブラリ。Firefox、Servo、DenoのWebGPU統合の中核として利用されているとREADMEに記載されている。

## 依存関係

- README記載のMSRVはwgpu本体がRust 1.87、テストまたはexamples実行時はRust 1.95。DX12のdxc利用には作業ディレクトリにdxcompiler.dll（最低1.8.2502）が必要。static-dxc利用にはstatic-dxc crate featureが必要。

## 実行条件

- examplesはリポジトリで `cargo run --bin wgpu-examples <example>` として実行できる。利用するバックエンドは `WGPU_BACKEND` にvulkan、metal、dx12、glのカンマ区切りで指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEはexamplesの案内とRustソースへのリンクを掲載し、リポジトリから `cargo run --bin wgpu-examples <example>` で直接実行する方法を示している。初学者向けにはLearn WgpuとWebGPU Fundamentalsを案内している。

## 変更履歴

- 2027-01-01: 初回登録
