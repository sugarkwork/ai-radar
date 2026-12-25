---
name: "EchoMusic"
genre: "tts-audio"
url: "https://github.com/hoowhoami/EchoMusic"
repo: "hoowhoami/EchoMusic"
stars: 4259
forks: 299
open_issues: 17
size_kb: 142271
language: "TypeScript"
created: "2026-02-04"
updated: "2026-12-23"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/bkdgiffug/status/2123599710904520919"]
fetched_at: "2026-12-25T09:08:18.950064+00:00"
---

# EchoMusic

## 出来ること

- 作者によると、macOS・Windows・Linux向けの音楽プレイヤー。楽曲検索、外部プレイリストのインポート、LRC/YRC歌詞表示、音声出力デバイス切替、DLNA/AirPlay投送、プラグイン追加に対応する。音声処理には10バンドEQ、LUFSラウドネス標準化、WAV/IRS空間音響、FFTスペクトル解析を備える。音楽リクエストはローカルサービスから各プラットフォームへ直接送信され、第三者プラグインは独自のネットワーク通信能力を持つ。

## 目的・背景

- デスクトップで音楽の探索、再生、歌詞表示、音響設定をまとめて扱うための第三者製プレイヤー。READMEは酷狗専用とはしておらず、网易云、QQ音乐、酷我、酷狗、汽水、Spotify、Apple Musicのプレイリスト取り込みを挙げている。

## 依存関係

- Electron 43.7、Vue 3.5、TypeScript 5.9、Vite 8、Pinia、SQLite、Node.jsを使用。音声エンジンはFFmpegでデコードし、SoundTouchで速度を処理する。Rustのnapi-rs拡張をビルドするため、C/C++ツールチェーンとLLVM/libclangが必要。LinuxではALSA、PulseAudio、PipeWireの開発ライブラリも必要。

## 実行条件

- 開発環境はNode.js 22.12以上、pnpm 9以上、Rust stable（音声モジュールの最低要件1.87）。WindowsではMSVC、Visual Studio Build ToolsのC++デスクトップ開発とWindows SDKを使用する。macOSではXcode Command Line Tools、LLVM、pkg-configを準備する。ネイティブ拡張のOS・CPUアーキテクチャは実行するElectronと一致させる。Linuxではecho-platform-adaptorのビルドは不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- OS別のビルド要件を準備し、git clone https://github.com/hoowhoami/EchoMusic.git で取得する。EchoMusicに移動して git submodule update --init --recursive、pnpm install を実行。native配下の各モジュールで npm install と npm run build を実行し、各ディレクトリに同名の .node ファイルが生成されたことを確認する。最後にルートで pnpm dev を実行する。READMEにはOS別の一括ビルド例と、libclang・音声ライブラリ・FFmpeg関連の対処法がある。

## 変更履歴

- 2026-12-25: 初回登録
