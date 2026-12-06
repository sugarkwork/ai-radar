---
name: "h3-hip.c"
genre: "video-gen"
url: "https://github.com/alexhegit/h3-hip.c"
repo: "alexhegit/h3-hip.c"
license: "MIT"
stars: 21
language: "C"
created: "2026-08-17"
updated: "2026-11-26"
forks: 2
open_issues: 8
commits_30d: 71
commit_cadence: "daily"
commits_90d: 100
size_kb: 44132
archived: false
flags: ["unverified"]
risk_notes: "投稿にはStrix Halo、R9700、MI300Xでの実測を含むが、提示されたREADMEではそれらすべての検証条件や個別結果を確認できない。READMEに記載された機能・性能値は作者側の報告であり、独立した実測ではない。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/linlin454136/status/2129085510438236583"]
fetched_at: "2026-12-06T05:34:35.882176+00:00"
---

# h3-hip.c

## 出来ること

- MiniMax-H3の推論エンジンをAMD GPU向けにHIPで実装。READMEはStrix Halo（gfx1151）、Radeon AI PRO R9700（gfx1201）、MI210（gfx90a）、MI300X（gfx942）を対応製品として挙げ、MI250/MI250Xはgfx90aを使うが性能計測対象外と説明している。CLIとローカルHTTPサービスのほか、ComfyUIノードを提供する。README記載の性能・高速化は作者側の報告。

## 目的・背景

- Apple Metal/macOS向けのantirez/h3.cを元に、同じCLIとモデルスタックをROCm上で動かすためGPUバックエンドをHIPで再実装したプロジェクト。

## 依存関係

- HIPおよびROCm GPU環境が必要。READMEではHIP_ARCHを対象GPUに合わせて指定するよう記載。モデル重みの入手条件や依存パッケージの全容は提示されたREADME抜粋からは確認できない。

## 実行条件

- 対応アーキテクチャはStrix Halo gfx1151、Radeon AI PRO R9700 gfx1201、MI210 gfx90a、MI300X gfx942。MI250/MI250Xもgfx90aを利用可能だが、READMEでは性能計測していないとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README抜粋にはビルド・実行コマンドの具体的な一連の手順は含まれていない。対象GPUに合うHIP_ARCHの指定が必要とされている。ComfyUIのセットアップ案内はdocs/wiki/ComfyUI.mdへのリンクとして案内されている。

## 変更履歴

- 2026-12-06: 初回登録
