---
name: "jev-seo"
genre: "coding-agent"
url: "https://github.com/AgriciDaniel/jev-seo"
repo: "AgriciDaniel/jev-seo"
license: "MIT"
stars: 1147
language: "Python"
created: "2026-09-22"
updated: "2026-12-24"
forks: 162
open_issues: 10
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 6828
archived: false
flags: ["unverified"]
risk_notes: "README記載の料金と評価結果は作者の説明・評価記録。独立した再測定はしていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/0xGky/status/2125257132018667533"]
fetched_at: "2026-12-28T03:53:27.055439+00:00"
---

# jev-seo

## 出来ること

- サイトのトップページURLを入力してクロールし、Google Search Centralに関連づけた52項目、Core Web Vitals、ページごとのJev判定をまとめる。修正項目を優先度・影響・工数・根拠・修正案・公式出典とともに出力し、同じ監査データからPDF、Excel、Markdownのレポートを生成する。CLIまたはClaude Code Skillとして実行できる。READMEでは、スコアは作業の優先順位付けに使い、検索順位や流入を予測しないとしている。

## 目的・背景

- 実サイトのクロール結果とページ内容の判定を一つの監査にまとめ、顧客向けレポートや修正進捗の管理に使うためのツール。READMEの評価記録では、同じ59ページを2回実行した際のスコア差は平均0.03以下と報告されている。これは作者の評価記録であり、READMEは別モデルによる判定も人間による正しさの確認ではないと説明している。

## 依存関係

- Python 3.10以上。PDF生成にはPangoテキストライブラリが必要。JavaScript実行後にのみ表示されるページを描画する場合はPlaywrightとChromiumが任意で必要。Google PageSpeed Insights APIを利用し、TypeSafe Jev APIキーがあればページ判定を行う。DataForSEOのユーザー名とパスワードを設定すると、任意の`--full`モードで順位・キーワード・被リンク等を追加する。

## 実行条件

- README記載の最短手順は、リポジトリをcloneし、Python仮想環境を作成して`pip install -r requirements.txt`を実行、`.env.example`を`.env`にコピーし、`bin/jevseo doctor`で確認してから`bin/jevseo run https://example.com`を実行する流れ。Claude Codeではフォルダを`~/.claude/skills/jev-seo`にリンクして`/jev-seo https://example.com`を実行する。TypeSafeキーなしでも監査は実行できるが、Jev判定は未評価となりスコアは部分監査として表示される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```sh
git clone https://github.com/AgriciDaniel/jev-seo.git
cd jev-seo
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
bin/jevseo doctor
bin/jevseo run https://example.com
```
`.env`には必要に応じて`TYPESAFE_API_KEY`を設定する。完全モードは`bin/jevseo audit https://example.com --full`。

## 変更履歴

- 2026-12-28: 初回登録
