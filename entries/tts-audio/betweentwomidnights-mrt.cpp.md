---
name: "mrt.cpp"
genre: "tts-audio"
url: "https://github.com/betweentwomidnights/mrt.cpp"
repo: "betweentwomidnights/mrt.cpp"
license: "MIT"
stars: 2
language: "C++"
created: "2026-12-09"
updated: "2026-12-27"
forks: 1
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 937
archived: false
flags: ["unverified"]
risk_notes: "README内の性能値やモデルとのパリティは作者の記載であり、独立検証ではない。投稿にあるQ4_K_M/Q8_0および音声変換モデルの容量、演奏中の楽器・ジャンル変更の条件は添付READMEでは確認できない。モデル重みにはリポジトリのMITライセンスとは別の利用条件がある。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131950486018269549"]
fetched_at: "2026-12-27T06:01:58.040270+00:00"
---

# mrt.cpp

## 出来ること

- READMEによると、MRT3は入力音声に合わせたライブ伴奏、MRT2はプロンプト・ノート・続きを生成する音声クリップから、オフラインまたはライブで生成する。MRT2はMIDIキーボード入力にも対応する記載がある。READMEは、MRT3の出力を入力に揃えた48 kHzステレオの伴奏ステムとして説明している。

## 目的・背景

- READMEでは、Google DeepMindのMagenta RealTime 3 v3.0.0およびMagenta RealTime 2を、ggmlを使ってC++へ移植したものと説明している。主にgary4localのdariusサービスなど下流アプリで使う設計とされる。

## 依存関係

- READMEのquickstartでは、CMakeとC++17コンパイラが必要。CUDAビルドにはCUDA Toolkitが必要で、VulkanビルドにはVulkan SDKが必要と記載されている。

## 実行条件

- READMEの例はCUDAバックエンドで、`-DGGML_CUDA_GRAPHS=ON`を有効にしてビルドする。READMEはリアルタイム動作にCUDA graphsが必要と説明する。リリースのランタイムパッケージはWindows（CUDAまたはVulkan）、Linux x64/arm64（Vulkan）、Apple Silicon（Metal）向けとされる。Apple Siliconでのライブ伴奏はREADME記載の試験環境では追従できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのquickstartに従い、サブモジュール込みでcloneし、CMakeでCUDA有効のReleaseビルドを行う。続いて`hf download`で`thepatch/Magenta-RealTime-3-GGUF`から`magenta-realtime-3-base-Q4_K_M.gguf`と`spectrostream-mrt3-F32.gguf`を取得し、`mrt-generate`に入力WAVと出力先、`--backend cuda`、`--role drums`などを指定して実行する。

## 変更履歴

- 2026-12-27: 初回登録
