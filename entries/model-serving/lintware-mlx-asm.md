---
name: "mlx-asm"
genre: "model-serving"
url: "https://github.com/lintware/mlx-asm"
repo: "lintware/mlx-asm"
license: "unknown"
stars: 108
language: "Metal"
created: "2026-12-04"
updated: "2026-12-26"
forks: 8
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3466
archived: false
flags: ["unverified"]
risk_notes: "READMEに標準のLICENSEファイルや利用許諾条件の記載を確認できず、ライセンスは不明。READMEのベンチマーク値は作者側の記録で、独立した実測としては確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KOF97AI/status/2136679702937104757"]
fetched_at: "2026-12-26T15:29:01.264534+00:00"
---

# mlx-asm

## 出来ること

- GGUF v2/v3のQ8_0、Q4_0、F16、BF16、F32重みを使うローカル推論エンジン。C11、手書きアセンブリ、Metal 3シェーダーを使い、CPUのISAに応じたディスパッチや、Apple Silicon GPUでの推論に対応するとREADMEに記載。OpenAI互換の`/v1/chat/completions`とAnthropic互換の`/v1/messages`をHTTP/SSEで提供し、BPEトークナイザーとStudio UIも同一バイナリに含む。性能数値はREADME記載の作者側測定であり、ここでは独立検証済みとは扱わない。

## 目的・背景

- 依存を抑えたC11・手書きアセンブリ・Metal 3の推論エンジンで、量子化TransformerをCPUとApple Silicon GPU上で動かすことを目的としている。READMEは、GGUF重みを`mmap`し、CPUカーネルとMetalで利用する設計を説明している。

## 依存関係

- READMEはMLX、PyTorch、CUDA toolkit、サードパーティのランタイムライブラリが不要と説明している。ビルドには`make`を使用する。

## 実行条件

- READMEに記載の対応環境はLinux x86-64およびmacOS/Apple Silicon。x86-64ではAVX-512 VNNIまたはAVX2系、ARM64ではI8MM、DotProd、NEONなどに応じた経路を説明している。`PORTABLE=1`ではアセンブリなしのC実装をビルドし、POSIXアーキテクチャで動かす手順も掲載。MetalバックエンドにはApple SiliconのMetal 3環境が必要。モデルのGGUFファイルは実行時に別途用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartでは、`make all`でビルドし、`make test`でCPUアセンブリおよびMetalカーネルを倍精度C参照と照合する手順を案内している。モデル実行例は`./build/mlx-asm path/to/model.gguf -p "質問" -n 64 --backend asm --threads 8`。Metal利用時は`--backend metal`を指定する。APIサーバーはモデルとバックエンドを指定して`--serve --host 0.0.0.0 --port 8080`を付けて起動する。

## 変更履歴

- 2026-12-26: 初回登録
