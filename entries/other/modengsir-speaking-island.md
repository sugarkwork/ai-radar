---
name: "开口小岛 · Speaking Island"
genre: "other"
url: "https://github.com/modengsir/speaking-island"
flags: ["unverified"]
risk_notes: "無料とする投稿に対し、READMEはオンライン音声プロキシを有料と記載。具体的な料金は不明。学習効果を示す実児童の試験データは提供されていない。"
repo: "modengsir/speaking-island"
stars: 171
forks: 27
open_issues: 0
size_kb: 4916
language: "TypeScript"
created: "2026-10-22"
updated: "2026-10-22"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/fhwofjow51260/status/2133905222733119526"]
fetched_at: "2026-12-23T11:02:20.597561+00:00"
---

# 开口小岛 · Speaking Island

## 出来ること

- 6種類の果物と6色を独立して選び、36通りの組み合わせで果物名、色、丁寧な依頼を練習する。英語の音声例と中国語の補助を表示し、録音が難しい場合は絵カードを選択できる。保護者画面では接続検査、識別結果の確認、JSON出力、進捗の消去が可能。音声判定は課題内容の達成判定であり、発音や口音の採点は行わない。

## 目的・背景

- 作者は小熊のアニメーションを使った英語導入教材として説明している。録音は保護者の同意後に開始する。アプリは録音をサーバーのファイルやDBに保存せず、最近の録音と識別記録はページのメモリに保持すると説明されている。外部音声APIや基盤ログの取り扱いは別途プライバシー資料を確認する。

## 依存関係

- Next.js App Router、React、TypeScript、Tailwind CSS。Node.js 22.13以降とnpmが必要。オンライン音声には百灵のAPIキーと対象モデルの利用権限が必要。モデル重みとDBは同梱されない。

## 実行条件

- 開発時は既定で127.0.0.1にバインドする。ブラウザ録音にはHTTPSまたはlocalhostとマイク権限が必要。 productionではMING_API_KEYとAPP_PASSWORDをサーバー側に設定してオンライン音声を有効化する。APP_PASSWORD未設定時は絵カードとキャッシュ音声を利用できる。コードはMIT、フォントはSIL OFL 1.1。

対応言語: READMEでは英語の発話練習、英語の固定配音、中国語の補助提示を説明。中文提示はブラウザの音声を使用。（出典: https://github.com/modengsir/speaking-island）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は npm ci、cp .env.example .env.local、npm run dev。実音声認識を使う場合は.env.localに自身のMING_API_KEYを設定して再起動する。保護者画面のサンプル音声接続検査で転写・理解サービスの状態を確認する。検査は実APIを呼び出す。

## 変更履歴

- 2026-12-23: 初回登録
