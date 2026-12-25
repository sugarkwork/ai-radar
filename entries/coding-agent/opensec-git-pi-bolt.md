---
name: "Pi-Bolt"
genre: "coding-agent"
url: "https://github.com/opensec-git/Pi-Bolt"
repo: "opensec-git/Pi-Bolt"
license: "MIT"
stars: 1226
language: "TypeScript"
created: "2026-10-02"
updated: "2026-12-25"
forks: 76
open_issues: 15
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 324277
archived: false
flags: ["unverified"]
risk_notes: "起動時間・CPU・メモリの数値はREADME記載の比較結果であり、独立した実測ではない。READMEが示すベンチマーク条件はPi-Bolt 1.0.0対Pi 1.4.0、Linux x86-64、1 CPU。元投稿の「CPU占用直降7倍」は、READMEの「40 prompts into a session」での7.7倍削減に近い表現。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2136356293103251546"]
fetched_at: "2026-12-25T18:44:49.232910+00:00"
---

# Pi-Bolt

## 出来ること

- Pi Coding AgentをAOTコンパイルし、ネイティブ実行ファイルとして動かす。READMEには、Piのコマンド、セッション、設定、プロバイダー、ログイン、拡張機能を引き継げると記載されている。サブエージェント、拡張機能のコンパイル、組み込み検索、ACP/MCP連携、AndroidアプリやLAN等を使ったリモート操作も案内されている。

## 目的・背景

- 起動時の解析・JITコンパイルを避けるため、実行ファイルのビルド時に関数を機械語へコンパイルする設計。README記載の比較では、Pi-Bolt 1.0.0とPi 1.4.0をLinux x86-64、1 CPUで測定し、入力可能になるまで423 ms対41 ms、40プロンプト後の1プロンプトあたりCPU時間352 ms対46 msなどを報告している。これらはREADME記載のベンチマーク値。

## 依存関係

- READMEの仕組みの説明では、BunがPiをバンドルしてJavaScriptCoreバイトコードへコンパイルし、AOTコンパイラが機械語を生成する。インストール済みPi設定はそのまま利用すると記載されている。

## 実行条件

- READMEのインストール案内はmacOS（Apple silicon）、Linux x86-64/ARM64、Windows x64、Android（アプリまたはTermux）を挙げている。Homebrew、npm、Scoop経由の導入方法も掲載。新規利用時は`/login`でプロバイダーに接続する案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS/Linux/AndroidのTermuxでは`curl -fsSL https://pi-bolt.opensec.in/install.sh | sh`、Windowsでは`irm https://pi-bolt.opensec.in/install.ps1 | iex`を実行し、プロジェクト内で`pi-bolt`を起動する。新規利用時は`/login`でプロバイダーに接続する。

## 変更履歴

- 2026-12-25: 初回登録
