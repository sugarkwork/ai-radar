---
name: "anima-cpu"
genre: "image-gen"
url: "https://github.com/robustonian/anima-cpu"
flags: ["unverified"]
risk_notes: "投稿中のMuse計測値はREADMEにも記載されていますが、READMEでは公開前ビルドの計測とされています。投稿の測定条件や独立した再現結果は確認できていません。共有CPUのため実行時間は変動するとREADMEに記載されています。"
repo: "robustonian/anima-cpu"
stars: 12
forks: 2
open_issues: 0
size_kb: 4839
language: "Python"
created: "2026-12-29"
updated: "2026-12-29"
archived: false
license: "MIT"
commits_30d: 38
commits_90d: 38
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/sep_is_heim/status/2137782766460903877"]
fetched_at: "2027-01-01T04:36:08.224386+00:00"
---

# anima-cpu

## 出来ること

- stable-diffusion.cpp（sd-cli）を使い、GPUなしのCPU環境でAnimaのイラストを生成する。キャラLoRAの変換・適用、参照画像を使うSnapRef、高速エンジン、fork独自のWebUIにも対応するとREADMEに記載されています。

## 目的・背景

- 空きメモリ約1.1GBのCPU環境でもAnimaを生成するための手順とスクリプトを提供するプロジェクトです。READMEによると、本家 sepiablue-ai/anima-cpu のforkで、WebUIを追加しています。

## 依存関係

- README記載の導入条件はLinux x86_64、curl、sha256sum、unzipまたはpython3です。sd-cliはlibgomp.so.1を使用し、SnapRef利用時は追加のアダプタを取得します。

## 実行条件

- READMEでは配布版sd-cliの実行にglibc 2.38以降が必要とされ、Ubuntu 24.04・Debian 13などを例示しています。Ubuntu 22.04・Debian 12では起動しないとの記載があります。AVX-512 VNNI対応CPUでは高速エンジンが自動利用され、非対応CPUでは元の計算で動作するとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は `git clone --depth 1 https://github.com/robustonian/anima-cpu ~/anima-cpu` の後、`bash ~/anima-cpu/install.sh` を実行するものです。生成手順はリポジトリ内の `skills/anima-cpu/SKILL.md` に案内されています。

## 変更履歴

- 2027-01-01: 初回登録
