---
name: "Basalt Ampere Next"
genre: "model-serving"
url: "https://github.com/Nevern1y/Basalt-Ampere-Next"
repo: "Nevern1y/Basalt-Ampere-Next"
license: "MIT"
stars: 1
language: "C++"
created: "2026-12-22"
updated: "2026-12-22"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 8364
archived: false
flags: ["unverified"]
risk_notes: "READMEのベンチマークは作者側の報告で、per-request測定データは公開リリース前のエンジンによるものと明記されている。公開版で同じ性能が得られるかは確認できない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/crazyMLguy/status/2135488322009182606"]
fetched_at: "2026-12-22T23:51:17.897478+00:00"
---

# Basalt Ampere Next

## 出来ること

- READMEによると、Windows上でNVIDIA RTX 30シリーズのGPUとシステムRAMを使ってQwen4 MoEモデルをローカル実行し、コーディングエージェント、ツール、チャット向けのOpenAI互換APIを提供する。対応パックではDFlash2による投機的デコード、ストリーミング、Responses、並列ツール呼び出し、JSON Schema、対応プロジェクターを使った画像入力をサポートすると説明されている。

## 目的・背景

- READMEでは、VRAMが最大12GBのAmpere GPUで、長い会話を維持しながら単一ユーザーの生成を高速化することを目標としている。上流の公式リリースではない独立保守プロジェクトと説明されている。

## 依存関係

- 配布ZIP利用時はPython 3.12 x64（pyランチャー付き）、Visual C++ Redistributable x64、CUDA 13.5互換のNVIDIAドライバー、AVX2対応x64 CPUが必要。READMEによるとZIPにエンジン、CUDAランタイムライブラリ、Pythonパッケージが含まれ、同ビルドではCUDA Toolkitとpip installは不要。

## 実行条件

- READMEでテスト済みとされる構成はWindows 11、RTX 3080 10GB、Ryzen 7 5700X、RAM 32GB、PCIe 3.0 x16。Windows ZIPはqwen4expパックを対象とし、README記載のテストパックはSwift-Max-v3-Q4とQwen3.8-Flash-Next with vision。拡張子が.basaltでも互換性は保証されず、GGUF・Safetensors・FITQの生ファイルは対象外とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のPython 3.12 x64、Visual C++ Redistributable x64、CUDA 13.5互換NVIDIAドライバーを用意する。2. ReleasesからWindows ZIPを取得し、書き込み可能なフォルダーに展開する。3. そのフォルダーでコマンドプロンプトを開き、モデルパスを置き換えて `Start-Basalt-Next.cmd --model "D:\Models\Swift.basalt" --alias local --scenario agent` を実行する。モデルの初回ロード後、ローカルダッシュボードまたはOpenAI互換APIを利用する。READMEは `--max-context N`、`--spec 0`、`--help` のオプションも案内している。

## 変更履歴

- 2026-12-23: 初回登録
