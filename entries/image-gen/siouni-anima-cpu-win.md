---
name: "anima-cpu-win"
genre: "image-gen"
url: "https://github.com/siouni/anima-cpu-win"
repo: "siouni/anima-cpu-win"
license: "MIT"
stars: 0
language: "C++"
created: "2026-12-30"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 27666
archived: false
flags: ["unverified"]
risk_notes: "READMEではWindows 11 x64とAVX2/FMA/F16C/BMI2対応CPUが実行条件。LLLiteは元投稿で動作未確認と報告されているが、READMEには機能と設定手順の記載がある。実機での動作や生成品質は独立確認していない。利用モデルや移植コード等には個別条件があるため、LICENSE・NOTICE.md・licenses/を確認すること。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/sep_is_heim/status/2138282507242197273"]
fetched_at: "2026-12-31T11:26:28.113229+00:00"
---

# anima-cpu-win

## 出来ること

- READMEによると、AVX2対応CPUで動作する画像生成エンジン、Windows向けGUIとCLI、ポジティブ・ネガティブプロンプト、Hiresの2段階生成、LoRA、SnapRef v3、LLLiteによる追加条件入力に対応する。LLLiteはHiresと同時利用できない。機能の実機動作は独立確認していない。

## 目的・背景

- 作者はanima-cpuを個人で実験的にWindowsへ移植したプロジェクトと説明している。

## 依存関係

- 配布版の実行にはMicrosoft Visual C++ 2015–2022 x64ランタイムが必要。画像生成には別配布のGGUFモデルを少なくとも1つ配置し、install-models-win.batでテキストエンコーダー、VAE、軽量VAEを取得する手順がREADMEにある。SnapRef・LLLiteの利用には各アダプターの追加取得が必要。

## 実行条件

- README記載の条件はWindows 11 x64、AVX2・FMA・F16C・BMI2対応CPU、メモリ16 GB以上推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ReleasesからWindows x64 AVX2用ZIPを展開する。2. 展開先にmodels-winフォルダを作り、READMEに記載された対応GGUFを1つ以上配置する。3. install-models-win.batを実行する。4. anima-gui.exeを起動してモデルと生成設定を選び生成する。CLIではsd-cli.exeにモデル、エンコーダー、VAE、プロンプト、寸法等を指定する。追加機能のモデルは必要に応じて導入する。

## 変更履歴

- 2026-12-31: 初回登録
