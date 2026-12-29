---
name: "ComfyUI-MAGI2Wrapper"
genre: "video-gen"
url: "https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper"
repo: "mesmerlord/ComfyUI-MAGI2Wrapper"
license: "unknown"
stars: 17
language: "Python"
created: "2026-12-28"
updated: "2026-12-28"
forks: 1
open_issues: 1
commits_30d: 68
commit_cadence: "daily"
commits_90d: 68
size_kb: 142309
archived: false
flags: ["unverified"]
risk_notes: "READMEはExperimental releaseと記載し、レンダーやレイヤーテストの完了を作者が報告しています。これらの結果は独立に確認していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/toyxyz3/status/2137674765813047696"]
fetched_at: "2026-12-29T00:52:35.917175+00:00"
---

# ComfyUI-MAGI2Wrapper

## 出来ること

- READMEによると、ComfyUIノードでMAGI-2を使い、テキストからの動画生成（T2V）と、入力画像を使う動画生成（I2V）を行えます。動画とステレオ音声を同時に生成すると説明されています。チェックポイント形式はINT4 ConvRot、NVFP4、W4A8 ConvRot、INT8 ConvRotで、テンプレートには480p・720pなどの選択肢があります。

## 目的・背景

- READMEは、重みをローカルSSDからストリーミングし、packed expertsを直接読むことで、より小さいチェックポイントをディスク上に置いて動作させる構成だと説明しています。

## 依存関係

- READMEにはComfyUI上で使用することが記載されています。I2VにはWan 2.2 VAEと最初のフレーム画像が必要との説明があります。その他の依存関係は、提示されたREADME本文から確認できません。

## 実行条件

- READMEは「one GPU」としていますが、提示された本文ではGPUの機種や必要VRAMなどの具体的条件を確認できません。480pはメモリ使用量を抑える開始設定として案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIの「Workflow → Browse Workflow Templates」からチェックポイントと解像度を選びます。またはREADME掲載のJSONワークフローを保存してキャンバスへドラッグします。まず480pを選び、I2VではWan 2.2 VAEと入力画像を用意します。HTTP APIでは対応する`*_api.json`を`prompt`オブジェクトとして使う、とREADMEに記載されています。

## 変更履歴

- 2026-12-29: 初回登録
