---
name: "Nostos"
genre: "other"
url: "https://github.com/BinCVER/nostos"
repo: "BinCVER/nostos"
license: "unknown"
stars: 230
language: "unknown"
created: "2026-12-04"
updated: "2026-12-26"
forks: 3
open_issues: 3
commits_30d: 39
commit_cadence: "daily"
commits_90d: 39
size_kb: 332505
archived: false
flags: ["unverified"]
risk_notes: "The repository does not provide the code yet. The README says the Windows app and browser demo are quantized versions with lower picture quality and place memory than the paper version; the reported results were not measured with those versions. The project’s software license is not specified in the supplied README. GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TheArthiAI/status/2132004473014976743"]
fetched_at: "2026-12-27T03:38:05.757981+00:00"
---

# Nostos

## 出来ること

- READMEによると、テキストプロンプトまたは参照画像から世界を生成し、W/A/S/Dで移動、矢印キーで旋回して探索できます。カメラが離れた場所へ戻った際の見た目を保つ仕組みとして、過去の視点のうち現在のカメラと重なるものを選び、単眼深度で現在視点へ再投影してから、学習済みreaderをDiTへ渡すと説明されています。READMEにはゲーム世界、シミュレーターのループ、主観視点での実験結果とベンチマーク数値も掲載されていますが、これらはREADMEが報告する評価であり、独立確認ではありません。

## 目的・背景

- インタラクティブな世界生成モデルでは、カメラが場所を離れて戻ると、その場所が変化してしまうことがあるとREADMEは説明しています。Nostosは、再訪した場所の見た目を保つ「place permanence」を目指す研究プロジェクトです。

## 依存関係

- READMEはHy-Nomasを基盤とし、モデルの重み、lifelong KV cache、テキスト・カメラインターフェースは変更しないと説明しています。ローカルWindowsアプリの実行条件は別途READMEに記載されています。

## 実行条件

- READMEに記載されたWindowsアプリの条件はWindows 11とNVIDIA GPU（24 GB、または解像度640 × 352の場合は16 GB）です。リアルタイム動作ではなく、キー入力1回につき2秒分の動画を生成し、RTX 4090では1280 × 704で約42秒、640 × 352で約8秒かかるとREADMEは記載しています。ブラウザー版はHugging Face ZeroGPU上の量子化プレビュー（832 × 480）として案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ブラウザーでHugging Face ZeroGPUのNostosデモを開くか、Windows 11アプリをリリースページから入手します。
2. テキストプロンプトまたは参照画像を用意します。
3. W/A/S/Dで移動し、矢印キーで向きを変えます。1回のキー入力で2秒分の動画が生成されます。

Windowsアプリの詳細なセットアップ手順はリリースページを参照するようREADMEが案内しています。

## 変更履歴

- 2026-12-27: 初回登録
