---
name: "MiniMax H3 for ncnn Vulkan"
genre: "video-gen"
url: "https://huggingface.co/nihui-szyl/h3-ncnn"
model: "nihui-szyl/h3-ncnn"
license: "other"
downloads: 1426
likes: 35
created: "2026-11-19"
updated: "2026-11-24"
flags: ["unverified"]
risk_notes: "投稿者の「3GB VRAMでどのコンピューターでも動作」「AMD・統合GPU・Appleチップを含むほぼ全機種対応」「オフラインで生成可能」という包括的主張は、確認した資料からは確認できません。READMEが求めるのはVulkan対応GPUとドライバーで、対応機種や動作実績の範囲は特定されていません。実際の実行結果・速度・生成品質は未確認です。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/AgentSparko/status/2127439009559261401"]
fetched_at: "2026-12-15T08:10:04Z"
---

# MiniMax H3 for ncnn Vulkan

## 出来ること

- モデルページは、このリポジトリをh3-ncnn-vulkan向けに変換したMiniMax H3の重みと説明しています。作者READMEによると、テキストから動画とステレオ音声を生成するほか、先頭・末尾フレーム指定や画像・動画・音声参照を使うワークフローがあります。これらは資料に記載された機能であり、本環境での生成結果は確認していません。

## 目的・背景

- MiniMax H3をncnnとVulkanを使う実装で動かすための変換済みモデルファイルです。作者READMEは、実行時にCUDA・PyTorch・Python・FFmpegを必要としないスタンドアロン実行ファイルとして説明しています。

## 収録ファイル

- モデルページによると、`h3/`以下にテキスト動画生成、先頭・末尾フレーム条件付け、マルチモーダル参照条件付けとステレオ音声に使う実行ファイル群が含まれます。READMEの標準T2VA用ファイル一式は約128GB、全モデルフォルダーは約206GBとされています。利用するワークフローにより追加ファイルが必要です。

## 実行条件

- 作者READMEはVulkan対応GPUとドライバー、選択したモデルファイル分のディスク容量、要求する解像度・フレーム数・プロンプト・参照素材に応じたRAMおよびVRAMを要件として挙げています。重みのページングには数十GBの空きがあるディスク上の一時ディレクトリーが必要です。READMEのメモリ表は特定条件下の予算であり、例として640×352・124フレームではRAM 1408MiB、VRAM 2304MiB、640×352・56フレームの連結動画ではRAM 1536MiB、VRAM 3072MiBです。OS別の配布物はLinux x86-64（glibc 2.28以上）、macOS universal（Apple silicon・Intel）、Windows x86-64と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルページの手順例は、モデルをローカルの`models`ディレクトリーに取得し、実行ファイルに渡す方法です。作者READMEの例：`hf download nihui-szyl/h3-ncnn --include 'h3/*' --local-dir models`。その後、パッケージルートで`h3-ncnn-vulkan -m models/h3 --help`を実行します。これは出典資料に掲載された手順で、実行確認はしていません。

## 変更履歴

- 2026-12-15: 初回登録
