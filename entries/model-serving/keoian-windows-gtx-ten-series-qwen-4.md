---
name: "Extensa for Windows: GTX 10系向けQwen4ローカル推論"
genre: "model-serving"
url: "https://github.com/Keoian/windows-gtx-ten-series-qwen-4"
repo: "Keoian/windows-gtx-ten-series-qwen-4"
license: "Apache-2.0"
stars: 4
language: "C++"
created: "2026-12-17"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 8276
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/ai_hakase_/status/2138121405170356723"]
fetched_at: "2026-12-30T15:46:46.439234+00:00"
---

# Extensa for Windows: GTX 10系向けQwen4ローカル推論

## 出来ること

- READMEによると、GTX 1070/1080/1080 Ti搭載のWindows PCでQwen4-35B-A3Bをローカル実行し、ブラウザのチャット画面やOpenAI・Anthropic互換APIから利用できる。画像入力、ストリーミング、ツール呼び出し、JSON Schema出力、`<think>`の分離に対応すると記載されている。GTX 1070での速度・長文脈・キャッシュ効果の数値はREADME記載の作者測定であり、ここでは独立に検証していない。

## 目的・背景

- ExtensaをWindowsおよびPascal世代GPU向けに調整したフォーク。READMEでは、GTX 1070の8 GB VRAMに収まるよう、GPUに重み・KVキャッシュ・一部エキスパートを置き、残りをRAM上のCPU処理に分ける構成を説明している。

## 依存関係

- README記載のビルド要件: Visual Studio 2022（C++によるデスクトップ開発）、CUDA Toolkit 12.9 Update 1、Python 3、`huggingface_hub`、`ninja`、Git、vcpkgとPCRE2。配布手順のモデル取得には合計約44.44 GiBが必要とされる。

## 実行条件

- README記載: 64-bit Windows 10/11、GTX 1070/1080/1080 Ti（8 GB以上）、NVIDIAドライバー576.57以上（528.33が最低条件）、RAM 32 GB、AVX2対応CPU、SSD空き容量約50 GB。READMEは他のNVIDIAカードには個別のビルド設定が必要としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の概要: VS 2022 x64 Native Tools Promptでリポジトリを`local-1070`ブランチから取得し、`configure.py --models=qwen4_moe --cuda-arch=61 --cuda-path "%CUDA_PATH%" --static --pcre2-dir C:\vcpkg\installed\x64-windows-static`を実行して`ninja`でビルドする。`hf download`でQwen4 NVFP4とDFlash2のモデルを取得後、`tools\windows-chat\start-chat-auto.cmd`を起動する。READMEは初回ロードに約1分と記載。

## 変更履歴

- 2026-12-30: 初回登録
