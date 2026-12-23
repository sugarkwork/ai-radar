---
name: "lfm3-metal"
genre: "model-serving"
url: "https://github.com/Liquid4All/lfm3-metal"
repo: "Liquid4All/lfm3-metal"
license: "unknown"
stars: 44
language: "Metal"
created: "2026-12-17"
updated: "2026-12-21"
forks: 6
open_issues: 2
commits_30d: 30
commit_cadence: "daily"
commits_90d: 30
size_kb: 10710
archived: false
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載がなく、ライセンスは不明です。投稿にあるGalaxy S26 Ultraでの実行・性能は、このリポジトリのREADMEでは確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135343187564888064"]
fetched_at: "2026-12-23T01:57:46.128797+00:00"
---

# lfm3-metal

## 出来ること

- READMEによると、LFM3-1.7BおよびLFM3-VL-2B向けのMetal 4推論エンジンで、DFlash2投機的デコーディングに対応します。公開GGUFファイルを重みとして使い、バッチサイズ1向けに作られています。README掲載のベンチマークでは、M5 Maxでテキストのサンプリング実行が1,353 tok/s、画像入力のサンプリング実行が1,283 tok/sです。これらはREADMEに記載された測定値であり、独立した実測ではありません。

## 目的・背景

- Apple siliconのMetal 4 Neural Acceleratorsを使い、対象モデルをMacおよびiPhoneで動かすための推論エンジンです。

## 依存関係

- MacではXcode Command Line Toolsとuvが必要です。初回実行時にuvがpyproject.toml記載のPythonパッケージを導入し、Hugging FaceからQ4_0 GGUFファイルを取得します。README記載のファイルサイズ目安はテキスト約1.5 GB、vision約2.4 GBです。

## 実行条件

- READMEではMetal 4 Neural Accelerators（MTLGPUFamilyApple10以降）を要件としています。MacはM5/M6ファミリー、iPhoneはiPhone 17/18ファミリー（A19/A20）とiOS 27以降が対象です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してディレクトリへ移動した後、Macで `make` を実行し、テキストモデルは `uv run chat.py`、visionモデルは `uv run chat.py --vision` で起動します。vision実行中は `/image PATH` で画像を添付できます。初回はモデルファイルのダウンロードと `models/` 内のエンジン用ファイル準備が行われます。

## 変更履歴

- 2026-12-23: 初回登録
