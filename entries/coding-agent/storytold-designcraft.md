---
name: "DesignCraft"
genre: "coding-agent"
url: "https://github.com/storytold/designcraft"
repo: "storytold/designcraft"
license: "Apache-2.0"
stars: 5677
language: "Rust"
created: "2026-10-01"
updated: "2026-12-27"
forks: 3771
open_issues: 1706
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 73792
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHubメタデータのライセンス値Apache-2.0と、READMEのライセンスバッジにあるMIT OR Apache-2.0が一致しません。 READMEのバッジはMIT OR Apache-2.0と記載していますが、取得済みGitHubメタデータのライセンス値はApache-2.0です。適用条件はREADMEだけでは確定できません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Ryrenz/status/2131096639909564569"]
fetched_at: "2026-12-27T23:44:33.955473+00:00"
---

# DesignCraft

## 出来ること

- デスクトップ出版とページレイアウトを行うRust製アプリ。READMEには、見開き・親ページ、テキストフレーム、段落・文字スタイル、表、テキスト回り込みなどの機能、IDMLの読み込み・書き出し、INDDの読み込み、PPTX・PNG・PDF・EPUBへの書き出しが記載されています。JSON制御チャンネルとMCPサーバーを通じて、エージェントからメニューや操作を扱えると説明されています。

## 目的・背景

- デスクトップおよびWeb向けのオープンソースなページレイアウト・出版スタジオとして紹介されています。

## 依存関係

- READMEによると、eguiフロントエンドのビルドにはRust 1.95以降が必要です。日本語用フォントは任意のビルド入力としてstorytold/craft-fontsを案内しており、利用できない場合はシステムフォントにフォールバックすると記載されています。

## 実行条件

- READMEにはmacOS、Windows、Linuxでのネイティブ実行と、WebAssembly経由のブラウザー実行が記載されています。Rust環境での起動例として `cargo run --release -p designcraft`、サンプル表示には `--sample` を付ける手順があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rust 1.95以降の環境でリポジトリを取得し、README記載の `cargo run --release -p designcraft -- --sample` を実行するとサンプルマガジンを開く手順です。日本語用フォントをビルド入力に加える場合はcraft-fontsを取得し、`CRAFT_FONTS_DIR`を設定して起動する例もREADMEにあります。

## 変更履歴

- 2026-12-27: 初回登録
