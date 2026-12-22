---
name: "Pyroclast"
genre: "model-serving"
url: "https://github.com/AlienTekOrigin/Pyroclast"
license: "unknown"
repo: "AlienTekOrigin/Pyroclast"
stars: 25
forks: 7
open_issues: 12
size_kb: 2713
language: "Rust"
created: "2026-12-20"
updated: "2026-12-22"
archived: false
commits_30d: 76
commits_90d: 76
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2135172601379238184"]
fetched_at: "2026-12-22T01:09:45.361351+00:00"
---

# Pyroclast

## 出来ること

- 公式READMEによると、PyroclastはAMD Radeonカードを使ってPC上で大規模モデルを実行するRust製ソフトウェアです。対応モデルとしてNemoChonk Nano 95B、Qwen4 35B-A3B、Muse Glimmer 1.5 30Bが掲載され、チャットアプリやコーディングツールからOpenAI互換の接続先として利用できます。READMEにはNemoChonk Nano 95Bの生成速度を192 tokens/sと記載しています。

## 目的・背景

- READMEは、モデルを自分のPC上で実行し、接続したチャットアプリやコーディングツールから使う用途を説明しています。接続できるのはPC上のプログラムで、同時に処理するモデルは1つとされています。

## 依存関係

- Windows向け手順ではRustとROCm 10.2が必要です。モデルファイルは別途ダウンロードします。

## 実行条件

- READMEの表では、RX 7900 XTXとRyzen 9 9950X3DまたはRyzen 9 5950X、Windows 11がテスト済みとされています。Linuxのテスト済み記載はNemoChonkのみです。他のRX 7000およびRadeon PRO W7000は「Should work」、RX 9000などは実験的とされ、RX 6000以前、NVIDIA、Intel、AVX2非対応CPU、ARM、macOSは非対応として挙げられています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsの場合、README記載の手順は次のとおりです。1) `AI`フォルダ内にWindows向けROCm 10.2を配置する。2) モデルのダウンロードコマンドでモデルを`AI\models`へ取得する。3) `AI`フォルダでPyroclastをcloneし、`cargo build --release`を実行する。4) `target\release\pyroclast.exe probe`でGPUを確認する。5) `target\release\pyroclast.exe serve --model muse`のようにモデルを指定して起動する。LinuxはREADMEからLinux向け手順へ案内されています。

## 変更履歴

- 2026-12-22: 初回登録
