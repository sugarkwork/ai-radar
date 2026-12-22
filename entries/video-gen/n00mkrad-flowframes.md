---
name: "Flowframes"
genre: "video-gen"
url: "https://github.com/n00mkrad/flowframes"
repo: "n00mkrad/flowframes"
license: "GPL-3.0"
stars: 2121
language: "Python"
created: "2020-11-23"
updated: "2026-05-20"
forks: 163
open_issues: 184
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1971830
archived: false
flags: ["unverified"]
risk_notes: "配布ビルドはREADME記載のitch.ioまたはPatreonから入手する。GitHubリポジトリにはビルドがなく、セルフビルド版の安定性とサポートは作者が保証していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135000332401025262"]
fetched_at: "2026-12-22T00:52:36.973228+00:00"
---

# Flowframes

## 出来ること

- 動画のフレーム補間を行うWindows GUI。READMEではRIFE（PyTorchおよびNCNN）、DAIN（NCNN）、FLAVR（PyTorch）の実装をサポートすると説明している。

## 目的・背景

- 動画やアニメーションのフレームを補間する用途。READMEは、2Dアニメーションでは重複フレームの除去が滑らかな補間に役立つと説明し、カメラ映像や3Dレンダリングなど重複のない素材では除去を無効にするよう案内している。

## 依存関係

- PyTorch実装を使う場合、README記載の要件はPython、PyTorch 1.5以降、opencv-python、sk-video、imageio。インストーラーは既定で依存関係を自動ダウンロードするとある。

## 実行条件

- Windows GUI。最低要件としてVulkan対応GPU（Nvidia Kepler以降またはAMD GCN 2以降）を記載。PyTorch実装には現代的なNvidia GPUが必要とされ、推奨構成はNvidia Maxwell以降のCUDA対応GPU、VRAM 6 GB以上、RAM 16 GB、現代的なCPU。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、itch.ioから配布版を入手する（最新ベータ版はPatreon）、インストーラーの指示に従って完了を待ち、Flowframesを起動する。README自体はビルドを配布していない。

## 変更履歴

- 2026-12-22: 初回登録
