---
name: "ACE Music V1 Flash V100 Fork"
genre: "tts-audio"
url: "https://github.com/kuraneko1/ACE-Music-V1-Flash-v100"
repo: "kuraneko1/ACE-Music-V1-Flash-v100"
license: "Apache-2.0"
stars: 3
language: "Python"
created: "2026-12-12"
updated: "2026-12-12"
forks: 1
open_issues: 1
commits_30d: 36
commit_cadence: "daily"
commits_90d: 36
size_kb: 5372
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度・VRAM・音質比較はリポジトリ作者による報告で、独立実測は確認していない。README内の一部比較は特定の旧V100ビルドを基準としており、公式版との比較では音楽出力がフレーム22から異なるとの記載がある。配布GGUFモデルのライセンス・利用条件はこのREADMEでは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/_ryu15_/status/2131721113134882955"]
fetched_at: "2026-12-27T09:39:09.512253+00:00"
---

# ACE Music V1 Flash V100 Fork

## 出来ること

- READMEでは、NVIDIA Tesla V100（Volta、sm_70）向けにACE Music V1 Flashを動作させるフォークとして紹介されている。CUDA/C++エンジンのsm_70向け修正、LMとAudioDecoderの最適化、WebUI PWAの追加を記載。README作者は30秒曲や長尺曲の生成時間、VRAM使用量も報告しているが、これらは独立検証された値ではない。

## 目的・背景

- READMEによると、公式upstreamのリリース54cc099はV100でDiTがアーキテクチャ非対応エラーによりクラッシュし、AudioDecoderとLMも遅くなるため、Volta向けに修正・調整したフォーク。READMEはTuring以降のGPUを対象外としており、Volta以外では公式リポジトリの利用を案内している。

## 依存関係

- READMEのQuick StartではRustのCargo、CMake、CUDA対応のC++ビルド環境、およびHugging Face CLI（`hf download`）を使用する。READMEに記載されたモデルは`higa2515/ACE-Music-V1-Flash-v100-GGUF`。個々の依存パッケージのバージョンや詳細な環境要件は、このREADME抜粋からは確定できない。

## 実行条件

- README記載の対象GPUはNVIDIA Volta sm_70（Tesla V100 16GB/32GB、Tesla PG500-216）。Quick StartはCUDAアーキテクチャ70を指定してC++エンジンをビルドし、`--backend cpp --lm-backend cpp --bits 16`でサーバーを起動する手順。README作者の報告では、構成によりVRAM約8 GiBから動作するが、これは作者の測定値であり独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、`cargo build --release --locked`を実行。続けて`cmake -S src/cpp -B src/cpp/build-sm70 -DCMAKE_BUILD_TYPE=Release -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=70 -DGGML_CUDA_FA_ALL_QUANTS=OFF`で構成し、`cmake --build src/cpp/build-sm70 -j$(nproc)`でビルドする。Hugging Face CLIで`higa2515/ACE-Music-V1-Flash-v100-GGUF`を`./models/ACE-Music-V1-Flash`へ取得し、README掲載の`ACEMUSIC_CPP_DIR=./src/cpp/build-sm70 ./target/release/acemusic serve --backend cpp --lm-backend cpp --bits 16 --draft-text 7 --draft-music 7 --models ./models/ACE-Music-V1-Flash --out ./outputs --port 23765`で起動する。

## 変更履歴

- 2026-12-27: 初回登録
