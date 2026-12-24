---
name: "Anytype Desktop"
genre: "other"
url: "https://github.com/anyproto/anytype-ts"
repo: "anyproto/anytype-ts"
license: "unknown"
stars: 9241
language: "TypeScript"
created: "2023-05-22"
updated: "2026-12-17"
forks: 620
open_issues: 240
commits_30d: 87
commit_cadence: "daily"
commits_90d: 100
size_kb: 990276
archived: false
flags: ["unverified"]
risk_notes: "AIエージェント拡張の具体的な使い方や機能は、提示されたREADMEでは説明されていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135836844306866335"]
fetched_at: "2026-12-24T05:32:59.004981+00:00"
---

# Anytype Desktop

## 出来ること

- 情報を集めてつなげる個人向けナレッジベース。ページ、タスク、Wiki、日誌などを作成でき、テキスト、データベース、カンバン、カレンダー、独自Typeのブロックを組み合わせられる。READMEはgRPC APIとAIエージェントによる拡張にも触れているが、エージェントの具体的な機能や設定手順は記載していない。

## 目的・背景

- 利用者が独自のデータモデルを定義できる、オフライン優先の個人用ナレッジベースとして説明されている。ローカル保存と任意のP2P同期、エンドツーエンド暗号化を特徴として挙げている。これらはREADMEの説明であり、独立した実測結果ではない。

## 依存関係

- デスクトップクライアントはElectronとTypeScriptで構成。ソースからのビルドではBunを使用する。Linuxではprotobuf-compilerとwell-knownの.protoファイルが必要。ARM環境ではkeytarのビルドにC++コンパイラ、Python 3、Pythonパッケージsetuptoolsが必要とREADMEに記載されている。

## 実行条件

- READMEはmacOS、Windows、Linux向けのデスクトップアプリとして案内している。試用する場合はリリースページのインストーラーを使うか、download.anytype.ioからダウンロードしてAny-IDでログインする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースビルドの概要: 1) リポジトリをcloneして移動、2) `bun install`、3) `./update.sh <macos-latest|ubuntu-latest|windows-latest> <arm|amd>`でミドルウェアとproto/JSON資産を取得、4) `anytype-heart`を用意して`make install-dev-js CLIENT_DESKTOP_PATH=../anytype-ts`を実行、5) `bun run generate:protos`（またはREADME記載の`bash scripts/generate-protos.sh --from-dist`）、6) `bun run update:locale`、7) `bun run dist:<linux|win|mac>`。新規チェックアウトでは生成物がないため、手順5を省略するとREADME記載のimportエラーが発生する。

## 変更履歴

- 2026-12-24: 初回登録
