---
name: "super-real"
genre: "3d-motion"
url: "https://github.com/ddalcu/super-real"
repo: "ddalcu/super-real"
license: "AGPL-3.0"
stars: 64
language: "Zig"
created: "2026-12-27"
updated: "2026-12-30"
forks: 8
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 25677
archived: false
flags: ["unverified"]
risk_notes: "投稿にある60–75 FPSなどの性能値や画質評価は、添付READMEでは確認できない。独立した実機検証も未実施。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2138840139187286114"]
fetched_at: "2027-01-01T08:32:32.941447+00:00"
---

# super-real

## 出来ること

- READMEによると、ブラウザー上で3Dヘッドを動かし、向きや表情を変えられる。カメラ許可後の顔追従、まばたき、視線移動、発話とリップシンクに対応する。追加の顔モデルや音声モデルは利用者が機能を選んだときにダウンロードされる。

## 目的・背景

- 独自の3Dエンジンを使わず、ZigコアをWebAssemblyにコンパイルし、WGSLシェーダーと小規模なWebGPUホストで動作するブラウザー向け3Dヘッドの実装。READMEは、形状をCPUでフレームごとに更新し、シェーダーで影、皮膚内の光の広がり、色処理を加えると説明している。

## 依存関係

- README記載のビルド環境はZig 0.17.1とWebGPU対応ブラウザー。顔追従用モデル、音声会話用言語モデル、追加のリップシンクモデルは選択時に外部から取得する構成。

## 実行条件

- Zig 0.17.1とWebGPU対応ブラウザーが必要。READMEの手順は `zig build` で `zig-out/web` にページを生成し、`python3 -m http.server -d zig-out/web` で配信するもの。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Zig 0.17.1とWebGPU対応ブラウザーを用意する。2. リポジトリで `zig build` を実行する。3. `python3 -m http.server -d zig-out/web` を実行し、表示されたローカルURLをブラウザーで開く。テスト手順として `zig build test` もREADMEに記載されている。

## 変更履歴

- 2027-01-01: 初回登録
