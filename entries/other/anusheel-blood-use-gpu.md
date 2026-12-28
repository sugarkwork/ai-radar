---
name: "blood-use-gpu"
genre: "other"
url: "https://github.com/anusheel/blood-use-gpu"
repo: "anusheel/blood-use-gpu"
license: "MIT"
stars: 8
language: "Objective-C"
created: "2026-12-27"
updated: "2026-12-27"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 66
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度向上、ゼロmalloc、DMA性能などは作者の報告で、独立した実測は未確認。GPUバックエンドの利用にはOS・GPU・SDKやドライバー等の条件があるため、READMEの対象マトリクスとビルド条件を確認すること。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137209071476588871"]
fetched_at: "2026-12-28T03:14:17.935055+00:00"
---

# blood-use-gpu

## 出来ること

- READMEによると、標準のBlood 0.0.24プロジェクトから利用できるGPUカーネルとPGO-Allocメモリスラブを提供する。対応バックエンドとしてApple Metal 4、NVIDIA CUDA、Vulkan 1.2 Computeを記載し、GPUが使えない場合のC99 CPUフォールバックも案内している。READMEには速度向上や割り当て回数に関する作者のベンチマーク結果も掲載されているが、独立検証は未確認。

## 目的・背景

- READMEは、コンパイラーのforkなしでBlood 0.0.24から複数のGPUバックエンドを使い、メモリスラブによる割り当てを行うことを目的として説明している。

## 依存関係

- 既存のBloodプロジェクトではnpmでパッケージを導入し、`package.blood`に`use_gpu`依存を追加する手順がREADMEにある。macOSではMetalを使い、Linux・WindowsではCUDAまたはVulkanの共有ライブラリをビルドできる。GPU用SDKの具体的なバージョン要件はREADMEに明記されていない。

## 実行条件

- README記載ではBlood 0.0.24が対象。macOS・iOSはApple Silicon向けMetal、Linux・WindowsはNVIDIA GPU向けCUDAまたは対応GPU向けVulkan、CPUフォールバックはx86_64/ARM64を対象とする。CUDA/Vulkanのネイティブ利用には各バックエンドのビルド環境が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既存のBloodリポジトリで次を実行する。

```bash
npm install blood-use-gpu
npx blood-use-gpu init
```

`package.blood`の`deps`に次を加え、READMEの例のように`use_gpu.Gpu`を利用する。

```blood
deps: [
    Dep { name: "use_gpu", allow_ffi: true },
]
```

ビルド例は`blood build --release --lto=thin`。スラブ設定の生成例は`npx blood-use-gpu profile --sizes 96,176,304,640 --out src/pgo_alloc.blood`。

## 変更履歴

- 2026-12-28: 初回登録
