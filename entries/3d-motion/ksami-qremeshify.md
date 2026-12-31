---
name: "QRemeshify"
genre: "3d-motion"
url: "https://github.com/ksami/QRemeshify"
repo: "ksami/QRemeshify"
license: "GPL-3.0"
stars: 1341
language: "Python"
created: "2024-09-23"
updated: "2024-10-08"
forks: 81
open_issues: 23
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 16611
archived: false
flags: ["unverified"]
risk_notes: "READMEではBlender 4.2以降、Windows対応とされ、Linux/macOSはテスト中。作者は高品質な四角形トポロジーを特徴として説明しているが、独立した品質評価は未確認。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138230114659778810"]
fetched_at: "2026-12-31T20:42:29.129773+00:00"
---

# QRemeshify

## 出来ること

- Blender拡張としてメッシュを四角形トポロジーにリメッシュする。対称化に対応し、シーム、シャープエッジ、マテリアル境界、フェイスセット境界を使ってエッジフローをガイドできる。細かな調整項目も用意されている。これらはREADMEに記載された機能で、品質の独立評価は未確認。

## 目的・背景

- QuadWild Bi-MDFを基盤とする、操作しやすい四角形リメッシャーとして紹介されている。READMEは基本操作でも良好な四角形トポロジーを得られると説明している。

## 依存関係

- READMEによると、外部プログラムのダウンロードや実行は不要。QuadWild Bi-MDFおよびQuadWildを基盤としている。

## 実行条件

- README記載の要件はBlender 4.2以降、Windows。LinuxとmacOSはテスト中とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Blenderで「Add > Mesh > Monkey」を選ぶ。
2. 2レベルのSubdivision modifierを追加し、続けてTriangulate modifierを追加する。
3. QRemeshifyパネルを開き、Preprocessを無効化、sharp angle thresholdを25に設定し、X軸のSymmetryを有効にする。

通常の利用では、Object modeの3D ViewでNキーを押してN-PanelからQRemeshifyを開く。再メッシュ時間は条件により長くなることがあるため、READMEはこまめな保存を勧めている。

## 変更履歴

- 2026-12-31: 初回登録
