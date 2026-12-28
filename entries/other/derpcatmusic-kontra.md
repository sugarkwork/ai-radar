---
name: "KONTRA"
genre: "other"
url: "https://github.com/DerpcatMusic/KONTRA"
repo: "DerpcatMusic/KONTRA"
license: "Apache-2.0"
stars: 270
language: "Rust"
created: "2026-10-01"
updated: "2026-12-28"
forks: 31
open_issues: 23
commits_30d: 40
commit_cadence: "daily"
commits_90d: 40
size_kb: 59983
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、購入したライブラリでも第三者プレーヤーでの再生が許可されるとは限らず、パーサーの再配布権も未解決。利用するライブラリの権利条件を別途確認すること。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Chenfacai0/status/2137423801126158769"]
fetched_at: "2026-12-28T08:46:24.582575+00:00"
---

# KONTRA

## 出来ること

- KontaktおよびUVI/Falconのサンプルライブラリを読み込み、再生するプラグイン。CLAP、VST3に対応し、macOSではAudio Unitにも対応。WindowsとLinuxではスタンドアロン版も利用できる。READMEはAlpha版とし、ライブラリの読み込み・再生や音・操作の再現には未対応部分があると説明している。

## 目的・背景

- 購入済みサンプルライブラリを再生する、無料のオープンソースサンプラーとして開発されている。

## 依存関係

- READMEから確認できる実行時の依存関係は不明。

## 実行条件

- リリースにはWindows x64、macOS Universal、Linux x64向けのアーカイブがある。プラグイン形式はCLAPとVST3、macOSではAudio Unitにも対応。スタンドアロン実行ファイルはWindowsとLinux向けに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 配布ページから利用環境向けのリリースを取得して起動する。スタンドアロン版はLinuxで `./KONTRA --help`、Windowsで `KONTRA.exe --help` を実行すると、オーディオ/MIDIデバイスとバッファのオプションを確認できる。ソースから実行する場合は `cargo run -p kontra-plugin --features standalone --bin kontra-standalone`。

## 変更履歴

- 2026-12-28: 初回登録
