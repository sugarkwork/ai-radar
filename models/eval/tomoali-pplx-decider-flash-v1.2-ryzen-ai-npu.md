---
name: "pplx-decider-flash-v1.2 for AMD Ryzen AI NPU"
genre: "eval"
url: "https://huggingface.co/Tomoali/pplx-decider-flash-v1.2-ryzen-ai-npu"
model: "Tomoali/pplx-decider-flash-v1.2-ryzen-ai-npu"
license: "apache-2.0"
downloads: 0
likes: 1
created: "2026-12-12"
updated: "2026-12-24"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2131760232783024516"]
fetched_at: "2026-12-27T08:33:15.016275+00:00"
---

# pplx-decider-flash-v1.2 for AMD Ryzen AI NPU

## 出来ること

- モデルカードの説明では、画像やテキストに関する選択式、Yes/No、スコア形式の質問に回答するPerplexityの4B decision modelを、AMD Ryzen AI NPU（XDNA 2）で実行できる。これは非公式変換版。

## 目的・背景

- Ryzen AI NPU上で画像を含む判定モデルをローカル実行するための変換モデル。作者は、Ryzen AI 7 PRO 350と32 GB RAMで、CPU attention実装の違いを比較した測定を掲載している。中央値は4.91秒から4.59秒に短縮し、1,105問中1,058問正解と報告。これらは作者の記載であり、独立した再測定ではない。

## 収録ファイル

- モデルカード記載では、language-npuにINT4言語モデル部と関連グラフ（2.05 GB）、vision-npuに画像エンコーダーと状態データ（0.61 GB）、runtimeにBF16 token embedding（1.27 GB）を収録。manifest.jsonには言語・画像関連ファイルのソースrevisionとSHA256が含まれる。モデルファイルのライセンスはApache License 2.0と記載。

## 実行条件

- Windows x64、Ryzen AI Software 1.9.0、対応するNPUドライバーが必要。モデルカードはruntime v0.3.0以降を指定。言語モデルの各sequenceは最大4,096 tokens、既定の画像面積上限は1,638,400 pixels。8層のfull-attentionはCPUで動き、projections、MLPs、Gated DeltaNet処理はNPUで動くと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの手順では、GitHubからWindows x64 runtime ZIPを取得し、展開先のPowerShellで `powershell -NoProfile -ExecutionPolicy Bypass -File .\setup.ps1`、続けて `powershell -NoProfile -ExecutionPolicy Bypass -File .\serve.ps1` を実行する。モデルカードにはPythonおよびHTTPの利用例へのリンクもある。

## 変更履歴

- 2026-12-27: 初回登録
