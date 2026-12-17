---
name: "X流量助手"
genre: "other"
url: "https://github.com/Eason0086/x-views-extension"
repo: "Eason0086/x-views-extension"
license: "unknown"
stars: 0
language: "JavaScript"
created: "2026-12-15"
updated: "2026-12-17"
forks: 0
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 14
size_kb: 193
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能およびインストール手順は独立に動作確認していない。AI生成・翻訳の品質、無料APIの提供条件や継続性、データ非収集の実装状況はREADMEから独立確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/yttySs/status/2133353558309507459"]
fetched_at: "2026-12-17T03:00:06.819788+00:00"
---

# X流量助手

## 出来ること

- READMEによると、Xの投稿に閲覧数・時間当たりの閲覧数・投稿評価を表示し、コメント等の数値やフォロー状態を示す。また、投稿動画のダウンロード、AI返信案の生成、ページ内翻訳、Markdownコピー、絵文字選択、認証済み露出目標の進捗記録などを備える。AI返信はOpenAI互換インターフェースを使い、既定値としてOpenRouterの無料モデルを記載。翻訳は無料インターフェースを利用すると説明されている。

## 目的・背景

- READMEは、Xの更新後に投稿下部で閲覧数が表示されなくなったため、閲覧データを補う拡張機能と説明している。

## 依存関係

- READMEは公開API api.fxtwitter.comからデータを取得すると記載。AI返信は利用者が設定するOpenAI互換インターフェースとAPIキーを利用し、既定モデルはOpenRouterのgoogle/gemma-4-26b-a4b-it:free、失敗時はopenrouter/freeへフォールバックすると説明。翻訳は無料インターフェースを利用するとの記載があるが、具体的な提供元・依存関係は不明。

## 実行条件

- README記載の手順はChrome拡張機能としての読み込み。Chromeで chrome://extensions を開き、開発者モードを有効にして、展開済みフォルダーを読み込み、Xのページを更新する。Chromeの対応バージョンや他のOS・ブラウザーの条件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: 1) リポジトリをダウンロードして展開する。2) Chromeで chrome://extensions を開き、開発者モードを有効にする。3) 「読み込んで展開」の操作で展開先フォルダーを選ぶ。4) Xのページを更新する。Ask AIを使う場合は、READMEによるとポップアップでAPIキーを設定する。

## 変更履歴

- 2026-12-17: 初回登録
