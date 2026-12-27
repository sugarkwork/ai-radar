---
name: "Vauss"
genre: "3d-motion"
url: "https://github.com/voyager-so/vauss"
repo: "voyager-so/vauss"
license: "unknown"
stars: 54
language: "Rust"
created: "2026-11-12"
updated: "2026-11-18"
forks: 5
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 19003
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能・品質数値は作者側の主張で、独立検証は未確認。READMEの取得内容が途中で切れているため、依存関係の詳細とライセンス条件は確認できない。GitHub上のライセンスも不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131267743030948181"]
fetched_at: "2026-12-27T20:30:17.441777+00:00"
---

# Vauss

## 出来ること

- 動画からGaussian splatを作成し、ブラウザーで探索できるシーン、Blender向けパック、ボクセルゲーム、Web用データ、ゲームエンジン向け衝突形状などに出力する。Blenderパックにはsplat PLY、生成に成功した場合のテクスチャ付きメッシュ、色付き表面ボクセル、インポート手順が含まれる。メッシュと表面ボクセルはメッシュ生成の成功が条件。READMEはSPZ形式の出力がBlender 5.3で利用可能と記載している。

## 目的・背景

- 撮影した場所や生成動画から、探索・撮影・Blender制作・ゲーム環境の試作に使える3Dシーンを構築するCLIとして説明されている。

## 依存関係

- READMEの確認できた範囲では、詳細な依存ライブラリ一覧は不明。ソースからビルドする場合はRustツールチェーンが必要と記載されている。

## 実行条件

- 公開previewのインストール対象としてLinux x64またはmacOS arm64を記載。Windowsではリリースアーカイブから手動インストールする案内がある。GPU 8 GBメモリ、システムRAM 16 GB、複数のCPUコアを開始時の目安としている。固定ドライバーはAIアカウント不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、`vauss run room.mp4 --goal "walk-through of my living room" --driver fixed --run-dir runs/room` で動画を処理する。続けて `vauss export-blender runs/room` でBlenderパックを出力できる。これは公式README上の手順であり、実機での再現は未確認。

## 変更履歴

- 2026-12-27: 初回登録
