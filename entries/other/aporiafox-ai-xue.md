---
name: "《AI学》：面向高中生与零基础读者的人工智能通识读本"
genre: "other"
url: "https://github.com/aporiafox/AI-Xue"
repo: "aporiafox/AI-Xue"
license: "unknown"
stars: 1195
language: "Typst"
created: "2026-12-04"
updated: "2026-12-15"
forks: 136
open_issues: 1
commits_30d: 34
commit_cadence: "daily"
commits_90d: 34
size_kb: 193188
archived: false
flags: ["unverified"]
risk_notes: "教材本文・PDF・画像等はCC BY-NC-SA 4.0で、商用利用には別途許諾が必要。テンプレートとスクリプトはMIT License。README内の成果物のページ数・ファイルサイズ等は作者の記載であり、独立確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/0xGky/status/2130172901714477539"]
fetched_at: "2027-01-02T03:28:12.357874+00:00"
---

# 《AI学》：面向高中生与零基础读者的人工智能通识读本

## 出来ること

- 高校生やAIの初学者向けに、Transformer、注意機構、KV Cache、混合専門家、長文脈、マルチモーダル、エージェント、幻覚の確認などを扱う通識教材。中国語の上下巻に加えて、独立した英語版下巻がある。

## 目的・背景

- READMEでは、高校数学を使って現代AIの仕組みや限界を説明する教材として位置付けている。

## 依存関係

- ソースからのビルドにはPython 3.10以上、Pythonパッケージtypst、matplotlib、pillow、numpy、記載されたフォントが必要。コンパクトな配布PDFの生成にはGhostscriptも必要と記載されている。

## 実行条件

- Windowsまたは一般的な中国語フォント環境を想定。PDFはGitHub Releasesから取得できるとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesからPDFを取得する。ソースをビルドする場合は依存パッケージを導入し、README記載の`python scripts/build_fast.py`を実行する。英語版下巻は`python scripts/build_vol2_en.py`でビルドする。

## 変更履歴

- 2027-01-02: 初回登録
