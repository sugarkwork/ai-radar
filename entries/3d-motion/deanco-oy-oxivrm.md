---
name: "oxivrm"
genre: "3d-motion"
url: "https://github.com/deanco-oy/oxivrm"
repo: "deanco-oy/oxivrm"
license: "Apache-2.0"
stars: 6
language: "Rust"
created: "2026-12-26"
updated: "2027-01-01"
forks: 2
open_issues: 0
commits_30d: 95
commit_cadence: "daily"
commits_90d: 95
size_kb: 5472
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能比較は記載された特定環境での作者測定で、README自身が「Only one other engine was measured, so all this says nothing about the rest.」と一般化を制限している。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2138983596513980479"]
fetched_at: "2027-01-01T22:14:23.358788+00:00"
---

# oxivrm

## 出来ること

- VRM 0.x/1.0アバターとVRMAアニメーションを読み込み、ポーズ、表情、視線、髪や服のスプリングを更新する。アニメーションのブレンド、リップシンク、FBX/BVH/VMDインポートにも対応するとREADMEに記載。付属レンダラーを使うか、独自レンダラーで描画できる。

## 目的・背景

- Rustのデスクトップアプリ、Bevyゲーム、WebページでVRMアバターを動かし、描画するためのライブラリ。

## 依存関係

- 導入手順ではRustを使用。描画にoxivrm-wgpuを使う場合は追加する。

## 実行条件

- READMEの最短例はRustと.vrmファイルを必要とし、アニメーションを使う場合は.vrmaファイルも指定する。Web向けの実行手順は別ガイドを参照する構成。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`cargo run --release -p oxivrm-wgpu --example viewer -- avatar.vrm dance.vrma`を実行する。アニメーション引数は省略可能。自作アプリでは`cargo add oxivrm`を実行し、描画も必要なら`cargo add oxivrm-wgpu`を追加する。

## 変更履歴

- 2027-01-01: 初回登録
