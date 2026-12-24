---
name: "顶会论文主图灵感画廊 / FigureForge"
genre: "link-inspiration"
url: "https://github.com/qwdwqfwq/topconf-paper-figure-gallery"
repo: "qwdwqfwq/topconf-paper-figure-gallery"
license: "unknown"
stars: 3218
language: "Python"
created: "2026-09-17"
updated: "2026-12-21"
forks: 141
open_issues: 11
commits_30d: 56
commit_cadence: "daily"
commits_90d: 100
size_kb: 2356955
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿本文の収録数3,452枚に対しREADMEは5,595枚（FigureForge検索対象は5,705枚）。また投稿本文はFigureForgeがブラウザー内で完結しモデルキーはローカルのみとするが、READMEは意味検索にバックエンドサービス、モデル機能にオンラインAPIが必要とする。投稿本文のSVG出力のみという説明に対しREADMEはpptx、vsdx、svg、draw.ioを列挙する。GitHub APIのlicense値unknownに対しREADMEにはコードMITバッジがある。 投稿本文とREADMEで収録数が異なります（投稿は3,452枚、READMEは5,595枚。FigureForgeの検索対象は5,705枚と記載）。投稿本文はFigureForgeがブラウザー内で完結し、モデルキーがローカルにのみ保存されると説明していますが、READMEは意味検索にバックエンドサービス、論文解析・参考図分析・画像生成にオンラインAPIが必要としています。READMEはエクスポート形式としてpptx、vsdx、svg、draw.ioを挙げています。GitHub APIのライセンス値はunknownですが、READMEにはコードのMITバッジがあります。各食い違いの確定条件は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Chenfacai0/status/2136060065245454732"]
fetched_at: "2026-12-24T14:00:43.482917+00:00"
---

# 顶会论文主图灵感画廊 / FigureForge

## 出来ること

- ICLR、ICML、NeurIPS、CVPR、ACL、AAAIの論文主図を会議・年・採択区分・視覚モードで絞り込み、タイトル・著者・キーワードで検索できます。FigureForgeは論文情報やPDFと参考図を使った主図初稿の作成手順をREADMEに掲載しています。README記載のエクスポート形式はpptx、vsdx、svg、draw.ioです。

## 目的・背景

- 論文の主図を作る際に、主要会議の図を検索・閲覧して構成や視覚表現の参考にするための画廊です。READMEでは図を論文ごとに1点選び、会議・年・著者・視覚モードを付けると説明しています。

## 依存関係

- 画廊の基本閲覧はフロントエンドのビルド不要とREADMEにあります。FigureForgeの意味検索はバックエンドサービスを利用し、論文解析・参考図分析・画像生成などのモデル機能はオンラインAPIを呼び出すと記載されています。README冒頭のPython 3.10+バッジはありますが、該当機能ごとの依存関係の詳細はこのREADME抜粋から確認できません。

## 実行条件

- READMEによると、画廊の基本閲覧・絞り込み・キーワード検索はローカルでオフライン利用でき、フロントエンドのビルドは不要です。FigureForgeのオンライン機能はバックエンドサービスとモデルAPIへの接続が必要です。投稿本文の「クローンしてダブルクリックで開ける」「キーはローカルだけに保存」という説明はREADMEの記述と一致しません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. オンライン画廊またはFigureForgeを開く。ローカル画廊を使う場合はリポジトリを取得し、フロントエンドを開く（READMEはビルド不要と説明）。2. FigureForgeで論文タイトルと要約を入力するかPDFをアップロードする。3. `framework`、`pipeline`、`architecture`、`conceptual`、`teaser`、`taxonomy`からモードを選び、同種の参考図を選択する。4. README記載の二段階手順では、参考図のレイアウト・要素・配色・階層を分析してから生成する。5. pptx、vsdx、svg、draw.io形式で出力する。FigureForgeのオンライン機能には接続とモデルAPIが必要。

## 変更履歴

- 2026-12-24: 初回登録
