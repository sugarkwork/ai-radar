---
name: "pyVideoTrans"
genre: "tts-audio"
url: "https://github.com/jianchang512/pyvideotrans"
repo: "jianchang512/pyvideotrans"
license: "GPL-3.0"
stars: 20180
language: "Python"
created: "2023-10-02"
updated: "2026-12-22"
forks: 2548
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 500780
archived: false
flags: ["unverified"]
risk_notes: "機能・性能の説明は公式READMEの記載に基づく。実用性や再現性は未確認。READMEは日本語の機能対応を明記していないため、日本語対応は不明。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ddny09/status/2135387227803050179"]
fetched_at: "2026-12-22T16:18:37.565200+00:00"
---

# pyVideoTrans

## 出来ること

- 動画の音声認識、字幕翻訳、複数話者への音声割り当て、音声合成、動画への合成を含む翻訳・吹き替えワークフローを提供するとREADMEに記載。音声・動画からの字幕生成、手動校正、CLI、WebUIも挙げている。F5-TTS、CosyVoice、GPT-SoVITSなどの音声クローンモデルとの統合も説明されている。

## 目的・背景

- 動画を別言語に変換するためのオープンソースツールとして紹介されている。ローカルオフライン構成とオンラインAPIの両方を利用できるという説明はプロジェクト側の記載。

## 依存関係

- ソース導入ではPython（README推奨は3.10）、FFmpeg、uvを案内。ローカルモデルを含む通常構成と、オンラインAPI用の軽量構成が示されている。WindowsのGPUアクセラレーションにはNVIDIA GPU、CUDA 12.8、cuDNN 9.11が必要との記載がある。

## 実行条件

- READMEはWindows、macOS、Linuxを掲げる。Windows 10/11向けには事前パッケージ版を案内し、展開後にsp.exeを起動する手順がある。ソースからはPython 3.10を推奨し、FFmpegの導入と環境変数設定を求めている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows: GitHub Releasesから事前パッケージ版を取得し、中国語文字や空白を含まないパスへ展開して、フォルダー内のsp.exeを起動する。圧縮ファイル内から直接起動しないようREADMEが注意している。ソース導入: FFmpegを準備し、リポジトリをcloneしてからuv sync、uv run sp.pyを実行する。

## 変更履歴

- 2026-12-22: 初回登録
