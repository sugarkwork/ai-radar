---
name: "ComfyUI-VideoToken Budget"
genre: "video-gen"
url: "https://github.com/yubanmayi/ComfyUI-VideoToken"
flags: ["unverified"]
risk_notes: "見積もり比較はreference videos、token billing、未対応解像度を除外し、READMEもプロバイダーの請求額と異なる可能性を明記している。金額は支出前に最新料金と条件を確認する必要がある。"
repo: "yubanmayi/ComfyUI-VideoToken"
stars: 1
forks: 0
open_issues: 0
size_kb: 9
language: "Python"
created: "2026-12-14"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/MissMaYio/status/2132694833802408294"]
fetched_at: "2026-12-26T10:54:49.276642+00:00"
---

# ComfyUI-VideoToken Budget

## 出来ること

- ComfyUIでHappyWan、Wan 3.0、Seedance 2.5、Seedance 2.5 Flashの公開USD料金を使って動画生成の費用を見積もり、比較する。ショット数、テイク数、動画尺、解像度、予算を設定できる。見積もりモードではAPIキーなしで使え、生成用プロンプトは有料生成を選ぶまでローカルに留まる。

## 目的・背景

- 動画生成を始める前に、複数ショットの予算を計画するためのComfyUIワークフロー。READMEによると、このプラグインはホスト型サービスを利用し、モデルウェイトは含まない。

## 依存関係

- READMEは追加のPythonパッケージ不要と説明している。ワークフロー表示にはComfyUI内蔵のPreview Anyノードが必要。

## 実行条件

- ComfyUIフォルダーからREADME記載のgit cloneコマンドで導入し、ComfyUIを再起動して `example_workflows/budget.json` を開きRunする。READMEは「recent version」としているが、具体的な最低バージョンは記載していない。任意の有料生成にはVideoToken APIキーをサーバー環境変数 `VIDEOTOKEN_API_KEY` に設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをComfyUIの `custom_nodes/ComfyUI-VideoToken-Budget` にcloneし、再起動後に `example_workflows/budget.json` を開く。まず見積もりモードでショット数、テイク数、尺、解像度、予算を設定して比較する。有料生成は別途キー設定が必要で、READMEはモデルや条件を確認し、`max_usd` を1回の送信で許容する最大見積額に設定する手順を記載している。

## 変更履歴

- 2026-12-26: 初回登録
