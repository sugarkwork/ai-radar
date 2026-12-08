---
name: "qwen4_fast"
genre: "model-serving"
url: "https://github.com/chenwainuo/qwen4_fast"
repo: "chenwainuo/qwen4_fast"
license: "unknown"
stars: 53
language: "Cuda"
created: "2026-12-06"
updated: "2026-12-08"
forks: 5
open_issues: 1
commits_30d: 45
commit_cadence: "daily"
commits_90d: 45
size_kb: 23495
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマーク値・比較・精度は作者による報告で、独立した再現確認はしていない。ライセンスはAPI測定値でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/ChenWainuo/status/2130020823109148778"]
fetched_at: "2026-12-08T15:33:30.755723+00:00"
---

# qwen4_fast

## 出来ること

- Qwen4-35B-A3BとDFlash2向けのネイティブC++17/CUDA・Metal 3.1推論エンジン。作者は、GGUF量子化（Q8_0まで）、NVFP4/MXFP6、OpenAI互換API（/v1）、ブラウザチャットUI、最大1MコンテキストをREADMEに記載している。速度・精度は作者の測定報告であり、GPUや量子化形式、設定によって異なる。

## 目的・背景

- 作者は、手元のハードウェアでQwen4-35B-A3Bをローカル実行し、llama.cppとの速度比較を行う目的で開発したと説明している。READMEではGPU別の測定条件、比較上の制約、ログの場所を示している。

## 依存関係

- READMEに記載された実装・実行基盤はC++17、CUDAまたはApple Silicon向けMetal 3.1。GPU別の比較ではllama.cppをベースラインとしている。個別環境で必要となる追加依存関係はREADMEの提供情報だけでは確定できない。

## 実行条件

- READMEはLinux、Windows、macOSでのOpenAI互換API利用を記載。CUDA GPUまたはApple Silicon Metal環境を対象とし、必要VRAM・コンテキスト長・量子化形式はGPU構成で異なる。作者の測定では16GB以上のGPUで全10,240専門家をVRAMに保持し、12GB GPUでは一部をホストRAM経由で利用すると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEには、ビルドや起動の具体的なコマンド手順が含まれていない。GPU別ベンチマークの条件と生ログの参照先はREADMEに掲載されている。

## 変更履歴

- 2026-12-08: 初回登録
