---
name: "ZeroChrome"
genre: "3d-motion"
url: "https://github.com/codejunkie99/zerochrome"
flags: ["unverified"]
risk_notes: "実験段階でLinux x86-64限定。CSS対応は一部に限られる。READMEは独自のMITライセンス制限を明記しており、具体的な制限条項は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "codejunkie99/zerochrome"
stars: 33
forks: 3
open_issues: 2
size_kb: 20944
language: "Python"
created: "2026-12-20"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/Av1dlive/status/2134679090196308020"]
fetched_at: "2026-12-21T06:44:44.204042+00:00"
---

# ZeroChrome

## 出来ること

- 作者によると、RemotionのTSXや.rsceneからChromiumを使わずにH.264/AACのMP4を生成する。Vulkan GPU合成、WASMプレイヤー、Studioも紹介されている。

## 目的・背景

- Rattleでレンダリング基盤を再実装する試作。速度、サイズ、形式検証の数値は作者の報告で、独立検証は行っていない。

## 依存関係

- ビルドにはブートストラップ済みのrattle/build/rattleが必要。ベンチマーク実行例はPython 3を使用。GPU経路はVulkanを使用する。

## 実行条件

- Linux x86-64のみ。Tailwind、Grid、SVGの対応範囲外では実装が不完全。破壊的変更の可能性がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブートストラップ済みの環境で `./scripts/build-o3.sh` を実行し、`packages/cli/bin/remotion-rattle render examples/product_launch.rscene out.mp4 --o3 --concurrency 4` でレンダリングする。

## 変更履歴

- 2026-12-21: 初回登録
