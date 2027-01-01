---
name: "PwP: Panoramas without Panoramas"
genre: "video-gen"
url: "https://github.com/PwP-360/PwP"
repo: "PwP-360/PwP"
license: "Apache-2.0"
stars: 12
language: "Python"
created: "2026-12-30"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 10186
archived: false
flags: ["unverified"]
risk_notes: "重みの利用条件はREADMEが参照するNOTICEを確認できず、投稿の「非商用なら無料」という説明を確定できません。Hugging Faceのゲート付きモデル利用にはアカウントでのログインと各ページでのアクセス承認が必要とREADMEに記載されています。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Machinedelusion/status/2138841895292080483"]
fetched_at: "2027-01-01T21:12:16.219065+00:00"
---

# PwP: Panoramas without Panoramas

## 出来ること

- ERPパノラマ、単一の透視画像、または複数カメラの同期フレームを入力し、カメラ軌道とテキストプロンプトを指定して360度ERP動画を生成できます。README記載の出力は1024×512、93フレーム、10 fpsです。

## 目的・背景

- 一般ドメインの360度動画で学習したStage Iのパノラマ事前学習モデルを、対象ドメインの透視マルチビュー動画でStage II適応する2段階構成です。READMEでは、対象ドメインの360度動画なしで適応する枠組みとして説明されています。

## 依存関係

- READMEのQuickstartではLinux x86_64、NVIDIA GPU（推論時に少なくとも64 GBのメモリ）、NVIDIAドライバー、uv、Hugging Faceアカウントを要件として挙げています。初回実行時にモデル重みをHugging Faceから取得します。

## 実行条件

- 推論にはNVIDIA GPUと少なくとも64 GBのメモリが必要とREADMEに記載されています。Cosmos-Predict2.5-2BとCosmos-Guardrail1はゲート付きページでアクセス承認が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `bash install.sh`でCUDA 12.8ビルドの`.venv`を作成し、`source .venv/bin/activate`で有効化します。2. Hugging Faceにログインし、README指定のゲート付きモデルページでアクセス承認します。3. 単一画像の場合は`python pwp_run.py --image <画像> --rig_json <リグ設定> --poses <カメラ軌道> --prompt_file <プロンプト> --model PwP-Stage2-Driving --out <出力先>`を実行します。`--rig_json`を省略するとPi3でFOVを推定します。

## 変更履歴

- 2027-01-01: 初回登録
