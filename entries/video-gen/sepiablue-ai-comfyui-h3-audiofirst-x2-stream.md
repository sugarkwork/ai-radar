---
name: "ComfyUI H3 AudioFirst X2 Stream"
genre: "video-gen"
url: "https://github.com/sepiablue-ai/ComfyUI-H3-AudioFirst-X2-Stream"
repo: "sepiablue-ai/ComfyUI-H3-AudioFirst-X2-Stream"
license: "GPL-3.0"
stars: 5
language: "Python"
created: "2026-10-13"
updated: "2026-10-22"
forks: 1
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 21
size_kb: 45573
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/sep_is_heim/status/2119676609758408896"]
fetched_at: "2026-11-23T14:30:03.573113+00:00"
---

# ComfyUI H3 AudioFirst X2 Stream

> 出典の確認日時: 2026-11-23 14:29 UTC ～ 2026-11-23 14:30 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ComfyUIでMiniMax H3の音声付き動画を生成するワークフローです。音声のみを先に生成して固定し、その後に映像を生成します。READMEでは標準設定とLBHを使う高速設定を説明し、さらに低解像度の初段処理と最終段のDiTブロック省略を組み合わせたspeed modeも紹介しています。速度と画質の数値はREADMEに記載された作者の測定結果です。

## 目的・背景

- 作者は、従来の高速設定で音声が金属的に聞こえる問題を抑えるため、音声を先に生成して固定する方式を説明しています。README記載の測定では、RTX 4070 12 GB上で14秒動画のspeed modeが99.8秒、fast (LBH) が126.0秒でした。作者はspeed modeの映像は細部がfastより柔らかくなると報告しています。

## 依存関係

- 標準設定は追加インストール不要とREADMEに記載されています。fast (LBH) とspeed modeはComfyUI-H3-LBH-X2-Stream、LBH 3D upscaler、F12 cacheが必要で、F12 cacheは初回実行時に自動準備されると説明されています。

## 実行条件

- READMEの測定環境はRTX 4070 12 GBです。speed modeの測定はComfyUI 0.42.0で、標準・fastの一部測定はComfyUI 0.38.0で行われています。READMEでは単一実行の値や、条件の異なる日付間比較が含まれることも明記されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明に沿って、ComfyUIで対象ワークフローを使い、まず8ステップの音声のみの処理を32 × 32のキャンバスで実行して音声を固定し、その後に映像パスを実行します。標準設定では動画の幅・高さを32の倍数にします。fastまたはspeed modeを使う場合は、記載されたLBH関連の追加依存を準備します。

## 変更履歴

- 2026-12-05: 初回登録
