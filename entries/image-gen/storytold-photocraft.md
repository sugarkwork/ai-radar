---
name: "PhotoCraft"
genre: "image-gen"
url: "https://github.com/storytold/photocraft"
flags: ["unverified"]
risk_notes: "READMEはearly alphaと明記。PSDの307/309件という結果は作者側の報告で、複雑なPSD全般の互換性や商用納品への適合性は保証されていない。"
repo: "storytold/photocraft"
stars: 85899
forks: 14857
open_issues: 10871
size_kb: 348095
language: "Rust"
created: "2026-09-30"
updated: "2026-12-25"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/LiuGuang710820/status/2133414880300732862"]
fetched_at: "2026-12-25T08:50:36.559075+00:00"
---

# PhotoCraft

## 出来ること

- READMEによると、レイヤー、マスク、調整レイヤー、レイヤースタイル、文字、ベクターを編集し、PSDを保存できる。UI、CLI、JSON制御チャネル、MCPサーバーから共通のコマンドを利用できると説明されている。

## 目的・背景

- Photoshopに近い操作体系を持つ、Rust製のオープンソース画像編集アプリ。作者はpsd-toolsのテストPSD 309件中307件で再保存後のレンダリングが維持されたと報告している。スマート選択はローカル実行と記載されている。

## 依存関係

- GPU合成にwgpuを使用し、Metal、Vulkan、DX12、WebGPUを挙げている。ビルド時の依存パッケージやバージョンは添付READMEの範囲では不明。

## 実行条件

- READMEはmacOS、Windows、Linux、FreeBSD、Webを対応対象として掲げる。スマート選択にはクラウドやアカウントが不要と記載。最低GPU要件やOSの対応バージョンは添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの作例では画像の対象領域を楕円選択し、Hue/Saturation調整レイヤーのマスクにする。調整値を変更すると選択領域に色調整を限定できる。インストールコマンドは添付範囲に記載されていない。

## 変更履歴

- 2026-12-25: 初回登録
