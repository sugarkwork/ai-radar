---
name: "meow"
genre: "other"
url: "https://github.com/SachinyadavAug20/meow"
flags: ["unverified"]
risk_notes: "Neovimとの63/63ケース一致と127msの起動時間は作者の報告。独立実測は未確認。"
repo: "SachinyadavAug20/meow"
stars: 0
forks: 0
open_issues: 0
size_kb: 7274
language: "Rust"
created: "2026-12-12"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 92
commits_90d: 92
commit_cadence: "daily"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/samtagon38824/status/2134702007491657841"]
fetched_at: "2026-12-20T22:16:58.890975+00:00"
---

# meow

## 出来ること

- Rust製のGPU描画GUIテキストエディタ。Vimモード、ファジーファイル検索、非同期ライブgrep、ミニマップ、テーマ変更、VS CodeのJSONテーマの読み込みを提供するとREADMEに記載。

## 目的・背景

- キーボード中心の編集環境を提供する。ワークスペース設定は明示的な操作時に作成し、セッション状態はリポジトリ外に保存する設計。AIプラグインは今後の構想。

## 依存関係

- Rust 1.87以降、GPUI。LinuxではWaylandまたはX11のシステムライブラリが必要。Nerd Fontは推奨。

## 実行条件

- READMEはRustツールチェーンとCargoによるビルドを案内。Linux以外の対応OSは添付READMEでは明示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `cargo install --path crates/meow-app --locked` を実行。`~/.cargo/bin` をPATHに追加し、`meow .` でワークスペースを開く。`Ctrl+p` でファイル検索を開ける。設定は `:meow init` で初期化する。

## 変更履歴

- 2026-12-20: 初回登録
