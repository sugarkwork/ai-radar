---
name: "Antibait"
genre: "other"
url: "https://github.com/mormonnegro/antibait"
repo: "mormonnegro/antibait"
license: "unknown"
stars: 7
language: "JavaScript"
created: "2026-12-07"
updated: "2026-12-08"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 904
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは確認できず、利用条件は不明。READMEの提示範囲が末尾で途切れているため、料金説明の全体は確認できない。README記載の機能・性能は作者の説明であり、独立検証は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2130293911742480675"]
fetched_at: "2027-01-02T02:03:40.719449+00:00"
---

# Antibait

## 出来ること

- READMEによると、Chrome/Brave拡張としてX、Reddit、YouTubeで既定動作し、設定すれば他のサイトでも投稿や見出しを解析して折りたためる。Jevの判定に加え、ローカル埋め込みと利用者の👍/🚫による個人フィルターを組み合わせる。しきい値や対象サイト、クリックベイト判定などを設定できる。これらはREADMEの説明であり、独立検証は未確認。

## 目的・背景

- READMEでは、怒りを誘う投稿やクリックベイトを見えにくくし、利用者のフィードバックに合わせてフィルターを調整する拡張として説明されている。

## 依存関係

- READMEに記載された構成は、投稿判定にJev（TypeSafe API）、ローカル埋め込みにmultilingual-e5-smallを使用する。

## 実行条件

- README記載の導入手順は、npmで依存関係を導入してビルドし、ChromeまたはBraveの拡張機能画面で開発者モードを有効にしてdist/を読み込む方法。Jev用のAPIキーと、約118 MBのローカルモデルのダウンロードが必要とされる。対応OSの詳細はREADME提示範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、`npm install`、`npm run build`を実行。Chrome/Braveの拡張機能画面で開発者モードを有効にして`dist/`を読み込み、設定画面にTypeSafeのキーを入力してテストし、ローカルモデルをダウンロードする。

## 変更履歴

- 2027-01-02: 初回登録
