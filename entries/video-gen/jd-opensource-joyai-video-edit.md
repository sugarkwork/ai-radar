---
name: "JoyAI-Video-Edit"
genre: "video-gen"
url: "https://github.com/jd-opensource/JoyAI-Video-Edit"
repo: "jd-opensource/JoyAI-Video-Edit"
license: "Apache-2.0"
stars: 2250
language: "Python"
created: "2026-08-04"
updated: "2026-12-03"
forks: 166
open_issues: 5
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 44
size_kb: 112248
archived: false
flags: ["unverified"]
risk_notes: "30 FPS at 720 × 1248 はREADMEに記載された作者側のdeployment benchmarkです。独立した実測値ではなく、手元環境での再現性は未確認です。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/awe0_io/status/2120888336680431789"]
fetched_at: "2026-12-07T17:41:16.059134+00:00"
---

# JoyAI-Video-Edit

## 出来ること

- 公式READMEは、ライブカメラ映像またはアップロード動画を、自然言語の編集指示に従ってフレーム到着に合わせて編集するシステムと説明しています。被写体や局所領域の編集、背景変更、スタイル・動きの変更、参照画像を使った編集を挙げています。README記載の30 FPS・720 × 1248は作者側のdeployment benchmarkです。

## 目的・背景

- READMEは、動画全体のアップロードや事前に決めた長さを前提とするオフライン編集から、映像を受信しながら編集するストリーミング生成へ移すことを目指すと説明しています。

## 依存関係

- READMEに記載された構成要素は、MLLMベースの条件エンコーダ、因果的video VAE、16Bパラメータのマルチモーダル拡散トランスフォーマーです。実行に必要なソフトウェア依存関係の一覧は、添付READMEでは確認できません。

## 実行条件

- READMEは、720 × 1248で30 FPSのエンドツーエンド処理性能をdeployment benchmarkとして記載しています。別の告知では単一のGeForce RTX 5090（32 GB）で840 × 480・24 FPS、単一のRTX PRO 6000（Blackwell）で840 × 480・24 FPSまたは720p・16 FPSと説明しています。これらは作者側の記述で、独立実測ではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはライブデモの手順として、ブラウザーでHugging Face Demoを開き、ウェブカメラを向けて編集指示を入力すると、編集映像がストリーミングされると案内しています。デモの利用条件や実行環境の詳細は添付READMEでは確認できません。

## 変更履歴

- 2026-12-07: 初回登録
