---
name: "chonk.cpp"
genre: "model-serving"
url: "https://github.com/V3sr/chonk.cpp"
repo: "V3sr/chonk.cpp"
license: "MIT"
stars: 308
language: "Python"
created: "2026-12-18"
updated: "2026-12-21"
forks: 24
open_issues: 7
commits_30d: 48
commit_cadence: "daily"
commits_90d: 48
size_kb: 20307
archived: false
flags: ["unverified"]
risk_notes: "速度、品質、必要メモリ、GPUでの動作結果はREADMEに記載された作者側の測定・報告です。独立した再現確認はしていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134259013726446017"]
fetched_at: "2026-12-21T20:54:32.534201+00:00"
---

# chonk.cpp

## 出来ること

- READMEでは、NemoChonk 95Bを12〜32 GBのNVIDIA GPUで動かす方法を案内しています。専門家層をVRAMに置き、残りをシステムRAMに置く構成と説明されています。単一リクエスト向けの起動例に加え、複数ユーザー向けのサーバー設定例もあります。

## 目的・背景

- 大規模モデルの推論を、限られたGPUメモリを使う環境で実行することを目指すプロジェクトです。READMEにはGPU別の速度表とベンチマーク方法への案内がありますが、数値はREADME記載の作者側の報告です。

## 依存関係

- READMEのQuickstartに記載された条件は、64-bit Python 3.10以降、CUDA対応NVIDIAドライバー、AVX2・FMA・F16C・BMI2対応のx86-64 CPUです。モデルファイルとMTP draftは別途用意します。

## 実行条件

- README記載では、NemoChonk Q8_0またはQ6_K向けにシステムRAM約64 GB、Compact H128-IQ3_S向けに約48 GBが目安です。GPUメモリや速度はGPUごとに異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartでは、WindowsはPowerShell、LinuxはBashでv2.0.0のCUDA用インストーラーを実行し、NemoChonk Q8_0モデルとMTP draftを同じフォルダーに置いてサーバーを起動します。例: `chonk -m NemoChonk-Nano-95B-A7B-Preview-Q8_0-MXFP4.gguf -md mtp-NemoChonk-Nano-Q3Kout-Q2Kexp.gguf -c 8192 -np 1`。ポート8080の`GET /health`がHTTP 200を返せば準備完了とREADMEにあります。

## 変更履歴

- 2026-12-22: 初回登録
