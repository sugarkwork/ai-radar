---
name: "Talk風Live翻訳"
genre: "other"
url: "https://github.com/yebisu0529-ship-it/talk-style-live-translation"
repo: "yebisu0529-ship-it/talk-style-live-translation"
license: "MIT"
stars: 58
language: "Rust"
created: "2026-11-05"
updated: "2026-11-16"
forks: 7
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 86
size_kb: 42918
archived: false
flags: ["unverified"]
risk_notes: "READMEで確認できる実機検証はWindows 11とRTX 4090の1台のみ。AMD・Intel GPUや他のPCでの動作は未確認。翻訳モデル、音声認識モデル、OCR等の利用条件は各コンポーネントのライセンスに従い、MITの対象はアプリ本体のソースコード。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/studio_yebisu/status/2138634084230602807"]
fetched_at: "2026-12-31T16:46:02.618243+00:00"
---

# Talk風Live翻訳

## 出来ること

- PCで再生中の英語音声をNemotron Speechで認識し、PLaMoで日本語に翻訳してチャット風に表示するWindowsアプリ。訳は音声再生中に更新され、吹き出しから英語原文を確認できる。入力文の簡易翻訳、YouTube字幕翻訳、多言語音声認識、範囲・画面・画像・ファイルの翻訳などもREADMEに記載されている。

## 目的・背景

- 英語の音声を聞きながら、日本語訳をメッセージアプリのような表示で確認できるようにする。READMEではNemotronとPLaMoをPC上で動作させる構成として説明されている。

## 依存関係

- 初回起動時に翻訳モデル、実行環境、英語の文章区切り補助、Nemotron Speechをダウンロードする。未導入のPCではMicrosoft Visual C++再頒布可能パッケージ（x64）が必要。YouTube字幕機能には同梱ChromeまたはEdge拡張を読み込む。多言語音声認識にはQwen3-ASR（GPU、数GB）またはWhisper（CPU、約4GB）を選択できる。

## 実行条件

- Windows x64用。NVIDIA GPU（CUDA、ドライバー551.61以上）、Vulkan対応GPU、またはCPUで翻訳を実行できる。翻訳モデルは0.8B・2B・8B・31Bから選択し、GPUのないPCでは0.8Bのみ選べる。READMEが明記する検証環境はWindows 11とRTX 4090の1台で、他のPCやAMD・Intel GPUは未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 対応あり。英語音声と簡易入力文を日本語へ翻訳。英語以外の音声では翻訳元言語を設定する。（出典: https://github.com/yebisu0529-ship-it/talk-style-live-translation）

## 最短手順

- GitHub Releasesから `talk-style-live-translation-1.0.0-win-x64.zip` を取得して展開し、`Talk風Live翻訳.cmd` を起動する。初回画面で翻訳モデルの大きさを選んで「はじめる」を押し、準備完了後に「● 聞く」を押して英語音声を再生する。README記載ではPythonやRustの事前導入は不要。

## 変更履歴

- 2026-12-31: 初回登録
