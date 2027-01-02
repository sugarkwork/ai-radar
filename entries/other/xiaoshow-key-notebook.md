---
name: "Key Notebook"
genre: "other"
url: "https://github.com/xiaoshow/key-notebook"
flags: ["unverified"]
risk_notes: "READMEによると、認証情報ファイルは平文で保存され暗号化されません。Touch IDはアプリ画面を保護しますがファイル自体は保護せず、AIエージェント向けの指示も強制機能ではありません。共有端末や高リスクの本番用マスターキーには不適とされています。"
repo: "xiaoshow/key-notebook"
stars: 0
forks: 0
open_issues: 0
size_kb: 890
language: "Swift"
created: "2027-01-02"
updated: "2027-01-02"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/KOF97AI/status/2139326820839457201"]
fetched_at: "2027-01-02T14:48:30.829615+00:00"
---

# Key Notebook

## 出来ること

- APIキー、ログイン情報、サーバー/SSH情報、一般メモ向けの4テンプレートとカスタム欄を持つmacOS用ノートです。項目ごとのコピー、秘密値のマスク表示、期限表示、クリップボード内容のローカルルールによる項目分割に対応するとREADMEに記載されています。READMEには、カード名でローカルJSONを参照するAIエージェント向け指示とPython例もあります。

## 目的・背景

- 開発用の認証情報をチャットへ貼り付けず、ローカルファイルからカード名で参照する用途として作者が説明しています。READMEは、アプリがネットワーク要求を行わない一方、保存データは平文であり暗号化されないこと、エージェント向け指示は強制されないことを明記しています。

## 依存関係

- READMEではSwiftUIのネイティブアプリで、サードパーティ依存なしとされています。ビルド手順にはXcode Command Line Toolsが必要です。

## 実行条件

- macOS 13以降。README記載のインストール手順は、リポジトリをcloneして `./build.sh install` を実行し、テスト、ビルド、アドホック署名、`~/Applications/Key Notebook.app` へのインストールを行います。実機での動作は独立確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/xiaoshow/key-notebook.git && cd key-notebook && ./build.sh install`。エージェント連携ではREADME掲載の指示を `CLAUDE.md`、`AGENTS.md` または `GEMINI.md` に記載し、カードのタイトルとフィールドを参照する構成です。

## 変更履歴

- 2027-01-02: 初回登録
